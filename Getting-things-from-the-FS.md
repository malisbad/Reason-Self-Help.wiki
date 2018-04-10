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