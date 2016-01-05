This is a place to assemble instructions for setting up LaTeX so that the book compiles to PDF.

## Development VM

It takes various steps to get this running properly.

### 1. Modify virtual machine settings
XeTeX does not run with the default 256 MByte. Change it to 512 MByte.

### 2. Change language and keyboard (optional)
After logging in (in text mode), switch language and keyboard to English: Type

    export LANG=C

before running startx. From the Xfce menu select "Settings / Keyboard", switch to "Layout" tab, disable "Use system defaults" option, klick "Add", select "USA / International (AltGr dead keys)", then activate new "us" layout in list.

### 3. Install missing packages:
Open a terminal window and run the following commands:
 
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

### 4. Modify ulix-book.nw:
* remove "hidelinks" option from "\usepackage[...]{hyperref}" command (this hyperref version does not like it -- why?)
* disable the font setting commands \set...font by placing a "%" character at the heads of the following lines (or find out how to install and enable the "Linux Libertine O", "Menlo" and "Linux Biolinum O" fonts in the VM):

Lines

    \setmainfont ...
    \setmathsfont ...
    \setmonofont ...
    \setsansfont ...

### 5. Try making
Now typing "make" in the tex-build/ directory should create a PDF file. Due to the changed fonts it will not look the same as the released PDF.


## OpenSuse 13.2
Assumption: LaTeX, including XeTeX, already installed

    sudo zypper in texlive-blowup   # contains "blowup" package

(work in progress, ignore this page for now...)
