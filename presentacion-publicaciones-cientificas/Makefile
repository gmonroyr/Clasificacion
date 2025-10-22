# Makefile

PDFLATEX = pdflatex
BIBTEX = bibtex
LATEXMK = latexmk

MAIN = slides/main.tex
OUTPUT = presentation.pdf

all: $(OUTPUT)

$(OUTPUT): $(MAIN)
	$(LATEXMK) -pdf $(MAIN)

clean:
	$(LATEXMK) -c

cleanall: clean
	$(LATEXMK) -C

.PHONY: all clean cleanall