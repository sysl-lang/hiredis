# redis

**Redis for sysl — the RESP reader, bound so that the wire stays the program's.**

*An independent sysl package for Redis. It is not affiliated with or endorsed by Redis's authors or trademark holders.*

```
dependencies {
  redis { git = "github.com/sysl-lang/hiredis", version = "0.1.4" }
}
```

The module is `sh.sysl.redis`: hiredis is what it is bound over, Redis is what a program is talking
to.

## There is no socket in this package, and that is the design

hiredis separates parsing from transport. `redisReader` is fed bytes and answers replies, and it never
opens, reads or writes a connection — so the connection stays yours:

```sysl
var r = reader()?

loop
    val n = sock.recv(chunk[..])?
    if n == 0 then break

    r.feed(chunk[0..<n])?

    loop
        r.next()? match
            Some(reply) -> handle(reply)
            None -> break
```

That is the same shape `sh.sysl.openssl`'s memory BIOs give, and it means the same reader serves a
plain TCP socket, a TLS `Stream`, a `libuv` read callback, or a test with no network at all.
`redisContext`, `redisConnect` and the blocking `redisCommand` are deliberately not bound — binding
them would make this package choose your I/O model.

**`requires` names `heap` and not `posix`**, which is that claim made mechanically: a program that
already has its bytes needs no network capability to parse them.

## `None` is the ordinary answer

A reply split across two packets produces `None` and then, once its last byte arrives, the reply. Only
`Err` means the stream is unusable, and it distinguishes a protocol error — carrying hiredis's own
sentence — from anything else. A client that treated a short read as a failure would break on any
reply larger than the path's MTU.

## A reply is an index, not a pointer

hiredis is generic over the reply object: `redisReaderCreateWithFunctions` takes seven callbacks, and
the `redisReply` struct everybody knows is merely the default set of them. **This package supplies its
own**, so there is no `freeReplyObject` here and nothing to own — every node goes into a `Buf` on the
reader, and a `Reply` is an index into it.

The card this came from proposed either adopting hiredis's pointer behind a `drop` or redirecting its
allocator. The second turns out to be **process-global** — `hiredisSetAllocators` takes no opaque and
writes an `extern` struct — so it could not be scoped to one reader. Supplying the callbacks removes
the question instead of answering it, and `hiredis.c`, where `redisReply` and `freeReplyObject` live,
is never even linked.

**A `Reply` is valid until its reader's next `next()`**, which is when the arena is reused. Copy
anything you mean to keep.

## RESP3 comes with the tier

Doubles, booleans, maps, sets, pushes, verbatim strings, big numbers and attributes are all in the
reader, so `HELLO 3` works and a pub/sub push is a `Kind.Push` rather than a surprise. Nothing extra
was needed for it — which is worth saying, because a binding that did RESP2 only would look identical
from the outside until somebody sent `HELLO 3`.

**A map's children alternate key and value**, so `len()` is twice the pair count.

## Commands are written here, not by hiredis

`redisFormatCommand` lives in `hiredis.c`, which is not linked, and it takes a printf-style format
string. A RESP command is an array of bulk strings and is four lines to write, so it is written in
sysl and **every argument crosses as a counted string**:

```sysl
sock.send(command_of(["SET", key, value]).view())?
sock.send(command(["SET".bytes, key, arbitrary_bytes]).view())?
```

A value holding CRLF, a quote, a NUL or what looks like a whole second command is still one argument.
There is nothing to escape and no format string to get wrong.

## Requirements

```
brew install hiredis              # macOS
sudo apt install libhiredis-dev   # Debian / Ubuntu
sudo pacman -S hiredis            # Arch
```

**Verified against hiredis 1.3.0 and 1.4.1.** The two agree on every layout this binding shares with
them — `redisReadTask` is 48 bytes with the same field offsets, the callback table is seven pointers
— which is what the assertions in the suite check rather than assume, so a release that reordered
something would fail a test instead of corrupting a parse.

**Nothing is vendored, and that was a decision rather than a default.** Eight other packages in this
org carry their C, and dropping the install step is worth something — but the reason those are
vendored does not apply here. miniz is carried so it can run on a microcontroller; hiredis cannot.
Measured: `read.c` and `alloc.c` both compile against newlib, and `sds.c` does not (`SSIZE_MAX`
undeclared), so a vendored copy would need **patching** to reach any embedded target — and a patched
copy is harder to keep current than an unpatched one. hiredis has had a CVE in this very reader
(CVE-2021-32765, the multi-bulk path), which is what falling behind costs.

## Testing

```
sysl test .
```

17 tests, and **not one of them opens a socket** — which is the whole benefit of binding this tier.
The wire forms are written out longhand from the RESP specification rather than captured from a
server: a captured byte string proves this agrees with whatever produced it, a written one proves it
agrees with the protocol.

Each was checked to be capable of failing. Taking a nil's kind from the task type, writing every child
to slot zero, clearing the arena on every call, and dropping a command's trailing CRLF each redden
between one and five tests — and three of those four were real bugs found that way, described below.

**The round trip was run against a real server**, since a corpus cannot prove the two halves fit
together. Against Redis 8.10.0: `PING`, `SET`/`GET`/`DEL`, a missing key answering nil, `RPUSH` and
`LRANGE`, `INCRBY`, an unknown command answering `-ERR`, and a six-byte value containing CRLF and a
NUL surviving `STRLEN` exactly. Then `HELLO 3` and, over RESP3, `HGETALL` as a map, `SMEMBERS` as a
set and `ZSCORE` as a double. That program uses `sysl.posix.net` and so cannot live in this package's
own suite without giving the package a network capability it deliberately does not have.

**AddressSanitizer** is clean on the suite and on that program, with instrumentation confirmed —
`nm -u` reports 21 symbols. Note what that does and does not cover: hiredis is a *system* library
here, so no flag of ours instruments it, and what ASan watches is this package's own half.

### Three bugs the tests found, all in the same place

Worth reading before changing the callbacks, because each looked right:

- **A nil's kind cannot come from the task type.** hiredis sets a task's type when it reads the type
  byte — `$` is a string — and only discovers the value is absent on reading the length `-1`. So a
  `$-1` arrives at `createNil` with the task still saying STRING, and taking the kind from it reports
  every missing key as an empty string. Which callback ran is the answer.
- **A container's children are not contiguous in creation order.** hiredis finishes an inner
  container's elements before returning to the outer one, so `*2 *2 :1 :2 *1 $1 x` creates them
  interleaved and an appending writer gives the outer array the inner array's first element. The fix
  is to reserve the run when the container is created and write each child to `first_child + task.idx`
  — which is what `idx` is for.
- **The arena may only be cleared once a reply has been handed over.** Clearing at the top of every
  `next()` loses the parent of every element arriving in a later packet, so an array split across
  packets reports one child of two.

And one that was not a bug in this package but reads like one: **hiredis stores the callback table's
pointer rather than copying it** (`r->fn = fn`), so the table has to outlive every reader made from
it. Built as a local, the reader parses happily against freed stack.

## What is missing

`redisContext` and the blocking API, on purpose. The async adapters, which belong with whichever event
loop a program chose. `redisReaderSetMaxBuf` and `maxelements`, which are worth exposing for a client
reading from somewhere untrusted. Nothing has asked for any of them.

## Checking the reader is released

A `redisReader` is small -- about 740 bytes -- and nothing in the suite notices one being leaked,
because the parsing is correct either way. What notices is the resident set over a loop:

```sysl
for i in 0..<50000
    var r = reader()?

    r.feed("+OK\r\n".bytes)?

    if r.next()?.is_none() then print("bad")
```

```
/usr/bin/time -l ./probe
```

**1.9 MB, flat against the same program at a thousand iterations.** Before `reader` returned a
`&Reader` it reached **38 MB**, which is the same program leaking one reader per iteration.

That is why the constructor hands back a box. A destructor runs when a box's strong count reaches
zero and for nothing else, so a `Drop` on a type nobody boxes is never called -- and a type
annotation at the call site does not fix it, because reading a value into a `&Reader` binding boxes
a *copy*.

