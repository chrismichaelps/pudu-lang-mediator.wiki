<p align="center">
  <img src="https://raw.githubusercontent.com/chrismichaelps/pudu-lang/dev/public/pudu-lang-short.png" alt="Pudu" width="120">
</p>

# Worked Programs

The repository's [`examples/`](https://github.com/chrismichaelps/pudu-lang-mediator/tree/main/examples)
directory holds complete programs, each answering 0 when it behaves as documented. CI runs every
one of them.

| Program | Shows |
| --- | --- |
| [`QuickStart`](https://github.com/chrismichaelps/pudu-lang-mediator/blob/main/examples/QuickStart.pudu) | a query, a command, and a notification |
| [`PipelineBehaviors`](https://github.com/chrismichaelps/pudu-lang-mediator/blob/main/examples/PipelineBehaviors.pudu) | an open timing behavior, an open audit pre-processor, a per-kind short-circuit, and a post-processor writing a context item |
| [`ExceptionHandling`](https://github.com/chrismichaelps/pudu-lang-mediator/blob/main/examples/ExceptionHandling.pudu) | exception handlers recovering a missing profile and actions reporting the rest, under both scopes |
| [`Notifications`](https://github.com/chrismichaelps/pudu-lang-mediator/blob/main/examples/Notifications.pudu) | one publication through all four built-in strategies |
| [`Streaming`](https://github.com/chrismichaelps/pudu-lang-mediator/blob/main/examples/Streaming.pudu) | a filtering stream behavior, collection, and a pulled reader |
| [`UntypedDispatch`](https://github.com/chrismichaelps/pudu-lang-mediator/blob/main/examples/UntypedDispatch.pudu) | a job runner draining envelopes of different kinds |
| [`Integrations`](https://github.com/chrismichaelps/pudu-lang-mediator/blob/main/examples/Integrations.pudu) | validation, console logging, and retries on one request |

Run one from a checkout:

```sh
pudu install --locked
pudu run examples/QuickStart.pudu
```

The chapters' programs (`Ex01First` through `Ex10Integrations`) are complete too: save one under
`src/` of a project that installed the package and run it as shown.
