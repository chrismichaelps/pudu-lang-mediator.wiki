<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Senders, Publishers, And Testing

A component that only sends depends on `Sender.Sender`; one that only publishes depends on
`Publisher.Publisher`. The mediator implements both, and so can a test double. A handler that
publishes through the mediator it belongs to captures a shared cell the program fills right after
the build:

```pudu
module Ex09Seams

import Std.Io as Io
import PuduLangMediator.Context as Context
import PuduLangMediator.Mediator as Mediator
import PuduLangMediator.Message as Message
import PuduLangMediator as Messaging
import PuduLangMediator.Notification as Notification
import PuduLangMediator.Publisher as Publisher
import PuduLangMediator.Registration as Registration
import PuduLangMediator.Request as Request
import PuduLangMediator.Sender as Sender
import PuduLangMediator.Utils.Shared as Shared

type Kinds = { signUp: Request.Kind[Str, Int, Str], joined: Notification.Kind[Str, Str] }

type Recording = { seen: Shared.Shared[Array[Str]] }

impl Publisher.Publisher for Recording {
  fn publish[N, E](self: &Self, subject: &Notification.Kind[N, E], notification: N, context: Context.Context) -> Messaging.Outcome[(), E] {
    let line = subject.info.name + " " + show(notification)
    Shared.update(&self.seen, |held: Array[Str]| held.push(line))
    Ok(())
  }

  fn broadcast(self: &Self, envelope: Message.Envelope, context: Context.Context) -> Message.Answer { Message.unheard(&envelope.info) }
}

fn signUpForm(sender: dynamic Sender.Sender, kinds: &Kinds, name: Str) -> Str {
  let outcome = sender.send(&kinds.signUp, name, Context.create())
  "form: " + Messaging.summarize(&outcome)
}

fn welcome(publisher: dynamic Publisher.Publisher, kinds: &Kinds, name: Str) -> Messaging.Outcome[(), Str] {
  publisher.publish(&kinds.joined, name, Context.create())
}

export fn main() -> Int {
  let kinds = Kinds{signUp: Request.kind("users.signUp"), joined: Notification.kind("users.joined")}
  let joined = kinds.joined
  let late: Shared.Shared[Option[Mediator.Mediator]] = Shared.shared(None)
  let users = Shared.shared(0)
  let mediator = match Mediator.build([
      Registration.handler(&kinds.signUp, fn(name: Str, context: Context.Context) -> Messaging.Outcome[Int, Str] {
          let id = Shared.change(&users, fn(count: Int) -> (Int, Int) { (count + 1, count + 1) })
          match Shared.current(&late) {
            case Some(itself) => Mediator.publishWith(&itself, &joined, name, context) ?
            case None => { return Messaging.refuse("the mediator is not built yet") }
          }
          Ok(id)
        }),
      Registration.notificationHandler(&kinds.joined, "greeter", fn(name: Str, _context: Context.Context) -> Messaging.Outcome[(), Str] {
          let _said = Io.writeLine("greeter: hello " + name)
          Ok(())
        })
    ]) {
    case Ok(built) => built
    case Err(invalid) => panic(Mediator.explain(&invalid))
  }
  Shared.update(&late, |_none: Option[Mediator.Mediator]| Some(mediator))
  let _form = Io.writeLine(signUpForm(mediator, &kinds, "ada"))
  let recording = Recording{seen: Shared.shared([])}
  let _welcomed = welcome(recording, &kinds, "grace")
  let _recorded = Io.writeLine("recorded: " + show(Shared.current(&recording.seen)))
  if Shared.current(&users) == 1 && Shared.current(&recording.seen) == ["users.joined \"grace\""] { 0 } else { 1 }
}
```

Check it and run it:

```sh
pudu check src/Ex09Seams.pudu
pudu run src/Ex09Seams.pudu
```

Output:

```
greeter: hello ada
form: Ok(1)
recorded: ["users.joined \"grace\""]
```

`signUpForm` takes any `dynamic Sender.Sender`; the program hands it the mediator. `welcome` takes
any `dynamic Publisher.Publisher`; the program hands it a recording double, and the test reads what
was published without building a mediator at all.

## Related

- [Untyped Dispatch](Untyped-Dispatch)
- [Integrations](Integrations)
