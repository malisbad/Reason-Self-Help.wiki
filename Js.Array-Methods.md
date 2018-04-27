Reduce:
```
let testArray = [|"a", "b", "c", "d"|];

let pleaseIgnore = Js.Array.reduce((acc, element) => acc ++ element, "");

Js.log(testArray |> pleaseIgnore); /* "abcd" */
```

Removing from a certain index:
```
let testArray = [|"a", "b", "c", "d"|];

let pleaseIgnore = Js.Array.findIndex(element => element == "c");

let result = testArray |> Js.Array.removeFromInPlace(~pos=2);

Js.log(testArray); /* ["c", "d"] */
```