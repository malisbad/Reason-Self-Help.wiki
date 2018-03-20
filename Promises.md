`.make()` takes a callback function with the signature `(~resolve, ~reject)`. This behaves largely
in the way that JS promises do, but with the pipe (`|>`) syntax to chain `.then()` and `.catch()` calls.

```
Js.Promise.make((~resolve, ~reject) => resolve(. 2))
|> Js.Promise.then_(value => {
     Js.log(value);
     Js.Promise.resolve(value + 2);
   })
|> Js.Promise.then_(value => {
     Js.log(value);
     Js.Promise.resolve(value + 3);
   })
|> Js.Promise.catch(err => {
     Js.log2("Failure!!", err);
     Js.Promise.resolve(-2);
   });
```

This can be tidied up a bit by wrapping the whole thing in parens, and calling like this:
```
Js.Promise.(
  make((~resolve, ~reject) => resolve(. 2))
  |> then_(value => {
       Js.log(value);
       resolve(value + 2);
     })
  |> then_(value => {
       Js.log(value);
       resolve(value + 3);
     })
  |> catch(err => {
       Js.log2("Failure!!", err);
       resolve(-2);
     })
);
```