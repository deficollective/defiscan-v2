MAIN = main
PDF = defiscan-v2.pdf
SOURCES = $(MAIN).tex preamble.tex $(shell find preamble sections tables -name "*.tex")
TECTONIC := $(shell command -v tectonic 2> /dev/null)

all: $(PDF)

$(PDF): $(SOURCES)
ifdef TECTONIC
	tectonic $(MAIN).tex
else
	pdflatex -interaction=nonstopmode $(MAIN).tex
	pdflatex -interaction=nonstopmode $(MAIN).tex
endif
	mv $(MAIN).pdf $(PDF)

clean:
	rm -f $(MAIN).aux $(MAIN).log $(MAIN).out $(MAIN).toc $(MAIN).synctex.gz

.PHONY: all clean
