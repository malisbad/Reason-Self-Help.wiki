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