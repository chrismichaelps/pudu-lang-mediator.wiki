<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Context And Cancellation

Every message carries a `Context`: a cancellation token every layer observes, and typed items
shared between the layers. An item is stored and read through a `Context.Key[T]` made once; it
reads back as exactly its type. A behavior may hand the rest of the pipeline a derived context —
`Context.expiring` adds a deadline — and the items stay shared:

```pudu
module Ex07Context

import Std.Io as Io
import PuduLangMediator.Context as Context
import PuduLangMediator.Mediator as Mediator
import PuduLangMediator as Messaging
import PuduLangMediator.Registration as Registration
import PuduLangMediator.Request as Request

type Tenant = { id: Int, region: Str }

export fn main() -> Int {
  let tenant: Context.Key[Tenant] = Context.key("tenant")
  let report: Request.Kind[Int, Str, Str] = Request.kind("reports.build")
  let mediator = match Mediator.build([
      Registration.behavior(&report, fn(_pages: Int, context: Context.Context, next: Request.Next[Str, Str]) -> Messaging.Outcome[Str, Str] {
          next(Context.expiring(&context, 50))
        }),
      Registration.handler(&report, fn(pages: Int, context: Context.Context) -> Messaging.Outcome[Str, Str] {
          let owner = Context.getOr(&context, &tenant, Tenant{id: 0, region: "none"})
          var page = 0
          while page < pages {
            Context.pause(&context, 20) ?
            page = page + 1
          }
          Ok(show(pages) + " pages for tenant " + show(owner.id) + " in " + owner.region)
        })
    ]) {
    case Ok(built) => built
    case Err(invalid) => panic(Mediator.explain(&invalid))
  }
  let context = Context.create()
  Context.set(&context, &tenant, Tenant{id: 7, region: "eu"})
  let quick = Mediator.sendWith(&mediator, &report, 1, context)
  let slow = Mediator.sendWith(&mediator, &report, 10, context)
  let leaving = Context.create()
  Context.cancel(&leaving, "user closed the tab")
  let cancelled = Mediator.sendWith(&mediator, &report, 1, leaving)
  for outcome in [quick, slow, cancelled] {
    let _said = Io.writeLine(Messaging.summarize(&outcome))
  }
  if quick == Ok("1 pages for tenant 7 in eu") && Messaging.isCancellation(&(match slow { case Err(failure) => failure case Ok(_) => Messaging.Refused("") })) { 0 } else { 1 }
}
```

Check it and run it:

```sh
pudu check src/Ex07Context.pudu
pudu run src/Ex07Context.pudu
```

Output:

```
Ok("1 pages for tenant 7 in eu")
The message was cancelled: the deadline passed
The message was cancelled: cancelled: user closed the tab
```

Cancellation is cooperative. A handler asks `Context.check(&context)?` between steps and waits with
`Context.pause(&context, millis)?`; both answer `Cancelled` with the token's reason once it fires.
`Mediator.send` uses a fresh context; the `…With` forms (`sendWith`, `publishWith`, `streamWith`,
`dispatchWith`, `broadcastWith`) take yours.

## Related

- [Streams](Streams)
- [Untyped Dispatch](Untyped-Dispatch)
