# Oort Diff Reporting

# Introduction

Oort comes with perl scripts for performing diffs on obo files, generating text, html and rss

# Details

See the OBO Jenkins reports for examples of diff reports.

E.g.

 - [cl-obo-diff](http://build.berkeleybop.org/job/build-cl/lastStableBuild/artifact/diffs/cl-obo-diff.html)
 - [cl-def-diff](http://build.berkeleybop.org/job/build-cl/lastStableBuild/artifact/diffs/cl-def-diff.html)

# Integration into a pipeline

See the reporting/ dir in the Oort distribution.

Adding these diffs to a release pipeline will require some perl knowledge. Best thing is to work from examples.

See:

 - [cl diffs Makefiles](https://code.google.com/p/cell-ontology/source/browse/trunk/src/ontology/diffs/Makefile)