Pattern taken from Reason Discord user Hao#5235

```
exception LoginRequired;

            Js.Promise.(
              doSomething()
              |> catch(error =>
                   Js.Re.fromString("LoginRequired")
                   |> Js.Re.exec(Js.String.make(error))
                   |> (
                     result =>
                       switch (result) {
                       | Some(_) => send(ShowLogin) |> resolve
                       | None =>
                         send(MarkAsFailed(error |> Js.String.make))
                         |> resolve
                       }
                   )
                 )
              |> ignore
            )
```