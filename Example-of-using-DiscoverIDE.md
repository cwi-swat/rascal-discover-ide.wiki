Example of using `discoverIDE()`:

```rascal
module util::TestIt

import util::IDE;
import ParseTree;

start syntax Program = "program";

@Parser{MyLang:myl}
start[Program] myParse(str src, loc l) {

}

@Parser{OtherLang:bla}
start[Program] otherParse(str src, loc l) {

}

@Popup{MyLang}
public Menu myMenu = menu("bla", []);


@Annotator{MyLang}
Tree myAnnotator(Tree input) {

}

@Outliner{OtherLang}
node bla(Tree bla) {
}
 
@Outliner{MyLang}        
node myOutliner(&T<:Tree input) {

}
```
