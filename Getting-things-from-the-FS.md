Good example of generating a hash table of SVG icons.
```
let iconsToSVG =
  List.fold_left(
    (h, fileName) => {
      Hashtbl.add(
        h,
        formatFileName(fileName),
        [%raw {|
          (function() {
            var fs = require("fs"); 
            return fs.readFileSync("../images/" + fileName).toString();
          }())
        |}]
      );
      h;
    },
    Hashtbl.create(100),
    icons,
  );
```

Good message regarding this function from the author:

_@jaredly oh duh, no not node. So is the move to add the svg loader (e.g. https://github.com/webpack-contrib/svg-inline-loader) to webpack config, and do[@bs.val] external require: string => string = "" and then require("path/to/imageFile") ?

edit: OK got it. I was confusing the node's require with webpack's. Just added svg-inline-loader to package.json and had my component require("svg-inline-loader!path/to/svg/images"); Thanks very much for your help(edited)_