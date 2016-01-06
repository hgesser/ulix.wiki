If you want to contribute to the Ulix project, please have a look at these notes.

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