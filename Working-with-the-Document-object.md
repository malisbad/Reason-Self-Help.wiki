```
type document;
/* Binds the document object to the variable "doc" */
[@bs.val] external doc : document = "document";

/*
  Sets a property (in this case "title") to a value that is passed in to it. Since the
  setting of the value in Javascript won't return anything, this should return unit.
  Accessed through the function "setTitle".
*/
[@bs.set] external setTitle : (document, string) => unit = "title";

/* Partially apply the document against the function you'll use to set the page title */
let changeTitle = (string) => setTitle(doc, string);

/*
  Invokes a function against the specified external (document in this case). The 2nd arg
  gets passed in to the function specified in the string. Returns a value of the type
  specified in the left of the "=".
*/
[@bs.send] external getElement : (document, string) => Dom.element = "getElementById";

/* partially applies doc against the function */
let getElementById = getElement(doc);
```