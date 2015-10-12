Welcome to the PicoXLSX4j wiki!

# Introduction
PicoXLSX is a port of [PicoXLSX for C#](https://github.com/rabanti-github/PicoXLSX). It is a small Java library to create Microsoft Excel files (XLSX for Office 2007 or newer) in an easy and native way. This means:

* No need for an installation of Microsoft Office
* No need for Office interop/DCOM or other bridging libraries
* No need for 3rd party libraries
* Pure usage of standard JRE

# Requirements
PicoXLSX4j was created with Java 7. But Java 8 may also work with minor or no changes. However, this was not tested yet. This will be implemented with a later release.<br>
The only requirement for development is a current JDK and JRE to run.

# Installation
## As JAR
Simply place the PicoXLSX4j.jar into the lib folder of your project and create a library reference to it in your IDE.
## As source files
Place all .java files from the PicoXLSX4j source folder into your project. The folder structure defines the packages. Please use refactoring if you want to relocate the files.

# Usage
The [Demo class](https://github.com/rabanti-github/PicoXLSX4j/blob/master/src/picoxlsx4j/demo/PicoXLSX4j.java) contains six simple use cases. You can find also the full documentation in the [Javadoc-Folder](https://github.com/rabanti-github/PicoXLSX4j/tree/master/dist/javadoc) or as Javadoc annotations in the .java files.<br>
