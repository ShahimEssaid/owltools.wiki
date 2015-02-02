# Rhino/JS wrapper on OWLAPI / OWLTools

# Introduction

PachyOwl allows you to script OWL in javascript

# Details

## Getting Started

Enter the REPL like this:

```
owlrhino
```

It can be useful to have a startup script for a particular ontology; e.g.

```
$ cat load-cl-edit.js 
load("cl-edit.owl");
var gen = new bbop.owl.Generator(g().getSourceOntology()); 
gen.idspace = 'CL';
gen.lastId = 10000; // CJM

print("Polluting...");
setClassVars();
```

Then start up like this (in the same directory):
```
owlrhino load-cl-edit.js
```

## Fast Term Generation

This this (after running the above startup):

```
t = gen.generateXP(epithelial_cell, part_of, lung);
t.render();
```

This will show:

```
{ id: "http://purl.obolibrary.org/obo/CL_0010023",
  label: "epithelial cell of lung",
  annotations: ann(has_related_synonym , "lung epithelial cell") ,
  definition: "a epithelial cell that is part_of a lung",
  equivalentTo: intersectionOf(epithelial_cell, someValuesFrom(part_of , lung) )
}
```

Note the rendering is valid executable js, as well as being semi-human readable.

You can go ahead and add this and save:

```
add(t);
save();
```

Note that the setClassVars() call "pollutes" your namespace with a variable for every OWL object. Try this:

```
js> print(alveolus)
<http://purl.obolibrary.org/obo/UBERON_0003215>
```



## How it works

There are essentially two components - a top level wrapper intended for use in a REPL, and an object-oriented API. The top level wrapper provides convenience at the expense of globals and functions in the main namspace. This API is more suited to production scripting.

## API: pachyowl.js

TODO - provide link to naturaldocs

## Wrapper

TODO - provide link to naturaldocs