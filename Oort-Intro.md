# Introduction to the Obo Ontology Release Tool

# Introduction

The Oort (Obo Ontology Release Tool) is an application to help manage ontologies and manage the ontology release process.

# Details

Oort can be used

 - Via the [[Oort Command Line|command line]]
 - Via an easy-to-install [Desktop application](OBOReleaseManagerGUIDocumentation)
 - Via the [java API](http://owltools.googlecode.com/svn/trunk/docs/api/owltools/ontologyrelease/package-summary.html)

The release manager takes as input an *editors* version of an ontology and creates a number of *release* versions in both obo and owl format.

These versions currently include:

  - The *main* version, with additional non-redundant links added via an OWL reasoner (i.e. *classified* in advance).
  - A *simple* version, which corresponds to the main version with any imported or "mireoted" classes removed
  - A version that has not had been reasoned over - the *non-classified* version

This will help to streamline the process of releasing an OBO ontology (or OWL ontology) by its editors.

Oort will also optionally perform MIREOT-like procedures to create a merged ontology bringing in subsets of external ontologies.

# OBO and OWL interconversion

The official *org.oboformat* converter as part of the [OWL-API](https://github.com/owlcs/owlapi) is used.

# Publications and specifications

 - [Original draft specification](https://docs.google.com/document/d/1VzlfrF29NpWonRLcUT3JZLEH5PoWa-wJxsrJstMKV8M/edit?hl=en_US&authkey=COeH6vMP)
 - [Modularization for the Cell Ontology](http://precedings.nature.com/documents/6685/version/1)