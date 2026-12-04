# Exemplo de Relatório de Laboratório — Engenharia Elétrica (IFG)

Exemplo completo de relatório técnico de disciplina usando a opção `[relatorio]` da `classe-ifg` (trabalho em dupla).

## O que este exemplo demonstra
- Uso de `\documentclass[relatorio]{formatacao/classe-ifg}` com `\autor`, `\sautor` (dupla) e `\disciplina`;
- Esquemático do ensaio desenhado em `CircuiTikZ`;
- Tabela experimental com alinhamento decimal automático (`siunitx` + `booktabs`);
- Gráfico comparativo (curva teórica + pontos medidos em bancada) em `pgfplots`;
- Referências automáticas no padrão ABNT.

## Arquivos Principais
- `relatorio-lab-rc.tex` — Arquivo mestre do relatório
- `relatorio-lab-rc.pdf` — PDF compilado (pronto para visualizar)
- `tex/` — Seções divididas (`01-introducao.tex` a `04-conclusao.tex`)
- `bib/bibliografia.bib` — Referências utilizadas

## Como Compilar
```bash
pdflatex relatorio-lab-rc.tex
bibtex relatorio-lab-rc
pdflatex relatorio-lab-rc.tex
pdflatex relatorio-lab-rc.tex
```
