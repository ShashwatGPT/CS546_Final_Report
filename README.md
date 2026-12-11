# Verifier-Gated Compression of Tool Schemas (ACL-format LaTeX source)

Build:  pdflatex main && bibtex main && pdflatex main && pdflatex main
(or upload the folder to Overleaf; main.tex is the root file)

- main.tex          root file: ACL preamble (\usepackage[final]{acl}; switch to [review] for anonymous submission) and one \input per section
- acl.sty, acl_natbib.bst   official ACL style files (github.com/acl-org/acl-style-files)
- references.bib    bibliography
- sections/         00_abstract ... 10_limitations_ethics (main paper), A_ ... M_ (appendices)
- figures/          all figures as vector PDFs: overview, interlingua, bfcl_frontier,
                    g_* (Appendix G baseline panels), h_* (Appendix H variant panels), pareto_* (Appendix M)
- main.pdf          compiled output
