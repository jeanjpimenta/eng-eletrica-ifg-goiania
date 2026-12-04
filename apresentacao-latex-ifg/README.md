# Apresentação Beamer — LaTeX para Engenharia Elétrica (IFG Goiânia)

Esta pasta contém o código-fonte e o PDF da palestra **"Domine o LaTeX na Engenharia Elétrica: Guia Prático para TCC, Iniciação Científica e Relatórios no IFG"**.

## Arquivos da Pasta
- `apresentacao-latex-ifg.tex` — Código-fonte Beamer (`16:9`, 23 slides) com paleta oficial do IFG (`#00592D`, `#2F9E41`, `#CD191E`).
- `apresentacao-latex-ifg.pdf` — PDF pronto para apresentação.
- `fig/` — Logotipos oficiais do IFG (`logoIFG.pdf` e `logo-ifg-vertical-goiania.png`).

---

## O que instalar para compilar localmente
- **Distribuição LaTeX:**
  - Windows: [MiKTeX](https://miktex.org/download)
  - Linux: `sudo apt install texlive-full` (ou [TeX Live](https://tug.org/texlive))
- **Pacotes utilizados:** `beamer`, `babel`, `lmodern`, `amsmath`, `amssymb`, `booktabs`, `tikz`, `listings`, `hyperref` (todos padrão no TeX Live e instalados automaticamente no MiKTeX).
- **Editores recomendados:** **ForjaTeX IDE**, **VS Code** + extensão *LaTeX Workshop*, ou [Overleaf](https://www.overleaf.com).

## Como compilar (2 passagens para atualizar o total de slides)
```bash
pdflatex apresentacao-latex-ifg.tex
pdflatex apresentacao-latex-ifg.tex
```
*(Ou utilizando `latexmk -pdf apresentacao-latex-ifg.tex`.)*
