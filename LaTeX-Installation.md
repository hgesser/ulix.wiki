This is a place to assemble instructions for setting up LaTeX so that the book compiles to PDF.

## Development VM
Switch language and keyboard to English: Type "export LANG=C" before running startx. From the Xfce menu select "Settings / Keyboard", switch to "Layout" tab, disable "Use system defaults" option, klick "Add", select "USA / International (AltGr dead keys)", then activate new "us" layout in list.

Install missing packages:
 
    sudo apt-get install texlive-xetex         # for xelatex
    sudo apt-get install texlive-latex-extra   # for "soul" and other packages
    wget http://mirrors.ctan.org/macros/latex/contrib//adjmulticol.zip
    unzip adjmulticol.zip
    cd adjmulticol
    sudo latex adjmulticol.ins
    TEXD=/usr/share/texmf-texlive/tex/latex
    sudo mkdir $TEXD/adjmulticol
    sudo mv adjmulticol.sty $TEXD/adjmulticol

(work in progress)


## OpenSuse 13.2
Assumption: LaTeX, including XeTeX, already installed

    sudo zypper in texlive-blowup   # contains "blowup" package

(work in progress, ignore this page for now...)
