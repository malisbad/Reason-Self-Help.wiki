Welcome to the reason-react-debug wiki!

Some/None:

Make the variant switch
````
let validations = (str) =>
	switch (str) {
    | Some(name) => Js.log(name)
    | None => Js.log("Nothing")
};
```

You *must* provide this function with an `option` type of result. This means your function will return a `None` or a `Some(<args>)`.

```
let returnName = name => {
  String.length(name) > 0 ?
  Some(name) : 
  None;
};
```