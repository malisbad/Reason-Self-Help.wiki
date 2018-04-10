Binding to an external library's function:

```
[@bs.module "<external library name>"] external <local variable name> : <args> => <return type> = "<function name>";
```

Using the `qrcode` library as an example:

```
[@bs.module "qrcode"] external toCanvas : (Dom.element, string) => unit = "toCanvas";

let generateQRCode = (element, string) => toCanvas(element, string);
```