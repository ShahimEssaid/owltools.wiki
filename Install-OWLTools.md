<!-- No auto-Table of Contents support! -->

# Introduction

This page documents two methods of installing owltools

There are two options to install the command-line version of OWLTools:

  1. [Building from Source](#building-from-source) (the hard way)
  1. [Downloading jars](#downloading-the-jar-and-script) (the easy way)

# Getting OWLTools

## Building from Source

See also: [README.md](https://raw.githubusercontent.com/owlcollab/owltools/master/README.md)

Requirements:

 - Git client
 - Maven

The command line version should be obtained from the Github repository of this site. Clone the owltools git repository onto your machine.
Change into the owltools directory and type the following:

```
git clone https://github.com/owlcollab/owltools.git
cd owltools/OWLTools-Parent
mvn clean install
```

This will trigger a complete maven build of all OWLTools projects and generate the required jars for execution. For more details on maven see [Maven How To](https://github.com/owlcollab/owltools/wiki/Maven-How-To).

A faster Maven build can be performed by skipping the Maven tests, and skipping the generation of Javadoc and source attachments. This type of build is useful after a successful initial installation to keep up with Git changes without doing a full build as described above. The command for this type of build is:

```
mvn -DskipTests=true -Dmaven.javadoc.skip=true -Dsource.skip=true clean install
```

You should now be able to run owltools from your target directory. For help:

```
./target/owltools -h
```

You may want to add this to your $PATH

## Downloading the jar and script

This option uses a pre-built JAR and script-wrapper instead of building owltools from the Java source. The JAR is built as part of the continuous building and test of the OWLTools project on a Jenkins server.

Go to http://build.berkeleybop.org/userContent/owltools/

Download [owltools](http://build.berkeleybop.org/userContent/owltools/owltools)

Note: you may need to make this file executable. Occasionally when downloaded files lose the "executable" permisison. You can do this with `chmod +x owltools`.

If you add this to your [PATH](https://en.wikipedia.org/wiki/PATH_(variable)), you can run owltools on the command line:

```
export PATH=$PATH:directory/to/where/you/downloaded/owltools/
owltools -h
```

# Using OWLTools on the command line

Once you have owltools in your PATH, you may begin using them on the command line. See the [wiki page](https://github.com/owlcollab/owltools/wiki/Command-Line-Examples) for examples.