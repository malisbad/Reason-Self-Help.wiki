Reduce:
```
let testArray = [|"a", "b", "c", "d"|];

let pleaseIgnore = Js.Array.reduce((acc, element) => acc ++ element, "");

Js.log(testArray |> pleaseIgnore); /* "abcd" */
```

Removing element at a certain index:
```
let testArray = [|"a", "b", "c", "d"|];

let pleaseIgnore = Js.Array.findIndex(element => element == "c");

let result = testArray |> Js.Array.spliceInPlace(~pos=2, ~remove=1, ~add=[||]);

Js.log(testArray); /* ["a", "b", "d"] */
```

Removing from a certain index:
```
let testArray = [|"a", "b", "c", "d"|];

let pleaseIgnore = Js.Array.findIndex(element => element == "c");

let result = testArray |> Js.Array.removeFromInPlace(~pos=2);

Js.log(testArray); /* ["c", "d"] */
```