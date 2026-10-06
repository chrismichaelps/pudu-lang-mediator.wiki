<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Pipeline Behaviors

A behavior wraps the rest of a request's pipeline: it may run `next`, change the context it runs
with, inspect or replace the outcome, or answer without running it. A behavior for one kind is a
function registered with `Registration.behavior`. An *open* behavior applies to every kind: it is a
type implementing `Open.Behavior`, whose `handleRequest` is generic in the request, response, and
error types. Open components read the kind's name, shape, and tags from `Message.Info`:

```pudu
module Ex03Behaviors

import Std.Io as Io
import PuduLangMediator.Context as Context
import PuduLangMediator.Mediator as Mediator
import PuduLangMediator.Message as Message
import PuduLangMediator as Messaging
import PuduLangMediator.Open as Open
import PuduLangMediator.Registration as Registration
import PuduLangMediator.Request as Request

type Tracing = { prefix: Str }

impl Open.Behavior for Tracing {
  fn handleRequest[Q, R, E](self: &Self, request: &Q, info: &Message.Info, context: Context.Context, next: Request.Next[R, E]) -> Messaging.Outcome[R, E] {
    let _in = Io.writeLine(self.prefix + " -> " + info.name + " " + show(*request))
    let outcome = next(context)
    let _out = Io.writeLine(self.prefix + " <- " + Messaging.summarize(&outcome))
    outcome
  }
}

type AdminOnly = {}

impl Open.Behavior for AdminOnly {
  fn handleRequest[Q, R, E](self: &Self, request: &Q, info: &Message.Info, context: Context.Context, next: Request.Next[R, E]) -> Messaging.Outcome[R, E] {
    if Message.hasTag(info, "admin") { Messaging.refuse("admins only") } else { next(context) }
  }
}

export fn main() -> Int {
  let double: Request.Kind[Int, Int, Str] = Request.kind("math.double")
  let purge: Request.Kind[Str, (), Str] = Request.tagged(&Request.command("cache.purge"), ["admin"])
  let mediator = match Mediator.build([
      Registration.openBehavior(Tracing{prefix: "trace"}),
      Registration.openBehavior(AdminOnly{}),
      Registration.behavior(&double, fn(n: Int, context: Context.Context, next: Request.Next[Int, Str]) -> Messaging.Outcome[Int, Str] {
          if n == 0 { Ok(0) } else { next(context) }
        }),
      Registration.handler(&double, |n: Int, _context: Context.Context| Ok(n * 2)),
      Registration.handler(&purge, |_key: Str, _context: Context.Context| Ok(()))
    ]) {
    case Ok(built) => built
    case Err(invalid) => panic(Mediator.explain(&invalid))
  }
  let four = Mediator.send(&mediator, &double, 2)
  let zero = Mediator.send(&mediator, &double, 0)
  let purged = Mediator.send(&mediator, &purge, "all")
  if four == Ok(4) && zero == Ok(0) && purged == Err(Messaging.Refused("admins only")) { 0 } else { 1 }
}
```

Check it and run it:

```sh
pudu check src/Ex03Behaviors.pudu
pudu run src/Ex03Behaviors.pudu
```

Output:

```
trace -> math.double 2
trace <- Ok(4)
trace -> math.double 0
trace <- Ok(0)
trace -> cache.purge "all"
trace <- The message was refused: admins only
```

Behaviors run in registration order, open and per kind interleaved, the first registered outermost.
`Tracing` sees every request and its outcome, `AdminOnly` refuses kinds tagged `admin` before their
handler runs, and the per-kind behavior answers `0` without calling the handler.

An open behavior cannot build a response or an error of the kind's types — it does not know them.
It runs `next`, answers what `next` answered, or refuses with `Messaging.refuse`.

The open traits have distinct member names (`handleRequest`, `beforeRequest`, `afterRequest`,
`onFailure`, `handleNotification`, `handleStream`), so one type may implement all of them.

## Related

- [Processors And Exceptions](Processors-And-Exceptions)
- [Integrations](Integrations)
