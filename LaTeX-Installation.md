This is a place to assemble instructions for setting up LaTeX so that the book compiles to PDF.

## Development VM
Switch language and keyboard to English: Type "export LANG=C" before running startx. From the Xfce menu select "Settings / Keyboard", switch to "Layout" tab, disable "Use system defaults" option, klick "Add", select "USA / International (AltGr dead keys)", then activate new "us" layout in list.

Install missing packages:
 
    sudo apt-get install texlive-xetex         # for xelatex
    sudo apt-get install texlive-latex-extra   # for "soul" and other packages

    TEXD=/usr/share/texmf-texlive/tex/latex
    for PK in adjmulticol bytefield idxlayout; do
      wget http://mirrors.ctan.org/macros/latex/contrib/$PK.zip
      unzip $PK.zip; cd $PK
      sudo latex $PK.ins
      sudo mkdir $TEXD/$PK
      sudo mv $PK.sty $TEXD/$PK/
      cd ..
    done
    sudo texhash


Modify ulix-book.nw:
* remove hidelinks option from hyperref option


(work in progress)


## OpenSuse 13.2
Assumption: LaTeX, including XeTeX, already installed

    sudo zypper in texlive-blowup   # contains "blowup" package

(work in progress, ignore this page for now...)
