# OWLTools Rhino (javascript) client

# NOTE

**NOTE** This has been superseded by https://github.com/cmungall/owl.js

# Introduction

Performing complex ontology processing in java can be cumbersome. One option is to use a JVM scripting language such as Groovy to connect to the OWLAPI and/or OWLTools. The heavy lifting is done in java, and the scripting operations in the scripting language.

You can use OWLTools with any JVM language. The OWLTools distribution comes with some handy javascript wrappers that can be run using the Rhino environment.

# Details

## Setup

There is no need to perform a separate installation of Rhino, js.jar comes with OWLTools. Just set your path to include the owlrhino bin

```
export PATH="$PATH:$HOME/OWLTools/OWLTools-Runner/contrib/"
```

(assumes a maven installation)

Now just type:

```
owltools
```

## Doing stuff

The owlrhino REPL (read-eval-print-loop) provides an interactive means of accessing OWLTools capabilities. In contrast to the owltools command line, there is a single session, meaning the ontology doesn't have to be reloaded every invocation.

You can do anything you can do in the [[Command Line Examples|owltools command line]] using the x() command. E.g.

```
x("go.owl -a nucleus")
```

will load GO and display ancestors of nucleus. After invocation, the ontology will remain loaded in memory. The OGW object can be accessed by means of the g() function, allowing executing of java methods

```
var classes = g().getSourceOntology().getClassesInSignature().toArray()
```

You can take advantage of js' functional programming features. E.g. to map the array of OWLClass objects above to labels:

```
var labels = classes.map( function(x) {return g().getLabel(x)} )
```

owlrhino loads a collection of handy REPL functions defined in owlrunner.js. This gives you a convenient shorthand. For example, you can parse DL class expressions using parseManx(expr):

```
x("http://purl.obolibrary.org/obo/cl.owl -r elk")
var x = parseManx("'develops_from' some 'neural crest cell'")
```

(Note you need to use single quotes to instruct the parser to treat these as labels which are mapped to IRIs for your convenience)

You can then use this in a query:

```
ncderivs = reasoner.getSubClasses( x, false ).getFlattened().toArray()
```

(the OWLAPI reasoner getSubClasses takes a boolean as final argument which is true if only direct inferred subclasses are required. the result structure is Node<Class> which we have to first flatten, then turn into an array for processing in Rhino)

You can compose these together using your own convenience functions. owlrunner.js (loaded automatically when you start owlrhino) has a few of these. E.g.:

```
function dlq(expr) {
    var x = parseManx(expr);
    return reasoner.getSubClasses( x, false ).getFlattened().toArray();
}
```

here is an example of a routine which will first ask the reasoner for all cells, and then for each cell write its derivatives:

```
function cellDerivs() {
  var cells = dql("'cell'");
  for (k in cells) {
    derivs = dlq("'develops_from' some "+cells[for (d in derivs) {
      print(g().getLabel(cells[k](k].getIRI());))+" develops from "+g().getLabel(derivs[}
}
```



## Finding out more

The file owlrunner.js contains a collection of handy wrapper functions. These are designed to be executed in a REPL, if you want to write scripts running in a production environment then you might want your own functions.

 - http://www.mozilla.org/rhino/

# Similar interfaces

 - Rob Hoehndorf has a collection of Groovy libraries that wrap the OWLAPI
 - Alan Ruttenberg has a lisp library "lsw" that performs analagous functions using ABCL
 - I wrote a prolog shell called POSH [http://ceur-ws.org/Vol-796/owled2011_submission_15.pdf](d]));)

# Future

Currently owlrhino depends on being hosted in a JVM in order to talk to OWLTools / the OWLAPI. In future this can be done using [[Web Services]], allowing the same javascript code to be used in a browser.