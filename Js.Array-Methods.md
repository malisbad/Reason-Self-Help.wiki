Reduce:
```
let testArray = [|"a", "b", "c", "d"|];

let pleaseIgnore = Js.Array.reduce((acc, element) => acc ++ element, "");

Js.log(testArray |> pleaseIgnore);
```