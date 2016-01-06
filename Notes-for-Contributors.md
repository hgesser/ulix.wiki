If you want to contribute to the Ulix project, please have a look at these notes.

## General Notes

* All of the Ulix book and source code is contained in one single file (ulix-book.nw). This is a direct consequence of the fact that the noweb tools (noweave, notangle) for Literate Programming do not support multiple source files.
* The generated kernel source code gets written to two regular source code files (ulix.c, start.asm). There is no limit on the number of files that can be generated from a noweb source file, so in principle it would be possible to create the typical source directory hierarchy as it is known from other operating systems. Since those files are considered write-only files (following the Literate Programming approach), it made no sense to create several files plus the required header files.

## Notes for Code Contributions

* If you find and fix an error in the Ulix code (C or Assembler, not a textual error in the book), please test your changes in the development VM that is provided via an external link.
* If you want to add a completely new feature to Ulix, please check against the list of publications whether this may have been done already -- there are several Bachelor theses by students who added new features to (older versions of) Ulix, and those have not been integrated yet, but it would make sense to use that already existing code.

## Notes for Book Contributions

* The source file for the book is ulix-book.nw. It is a noweb file, that is, a LaTeX file with noweb-formatted source code which will be transformed into ulix-book.tex using the noweave command.
* You will need some general familiarity with LaTeX.
* In order to refer to an identifier, use noweb's [[identifier]] syntax (instead of {\tt identifier} or other ways to produce fixed-size font output).
* In order to refer to a code chunk, use noweb's [[<<chunk name>>]] syntax.
* When adding a new section etc. please make your text lines no longer than 80 characters. That makes it easier to view the changes. (Note that the current source file does not consistently follow this rule.)

It is likely that these lists of notes will grow over time.