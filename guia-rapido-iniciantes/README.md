# Guia Rápido para Iniciantes (Material para Impressão)

Esta pasta contém documentos enxutos de **1 página A4 cada**, pensados para perder o medo do LaTeX e para serem **impressos e distribuídos** em sala de aula:

1. **`cola-rapida-latex.pdf`** — *Cola Rápida de LaTeX para Engenharia Elétrica* (1 página frente única): resumo dos comandos essenciais, matemática, figuras, citações ABNT e caracteres reservados.
2. **`tradutor-de-erros.pdf`** — *Tradutor de Erros Comuns em LaTeX* (1 página): tabela direta com os 6 erros/avisos mais frequentes e como resolvê-los rapidamente.
3. **`meu-primeiro-documento.pdf`** — *Meu Primeiro Documento em LaTeX* (1 página): exemplo mínimo de ~20 linhas com `\documentclass{article}` para mostrar que não é preciso decorar nada complexo para começar.

## Como Compilar
```bash
pdflatex cola-rapida-latex.tex
pdflatex tradutor-de-erros.tex
pdflatex meu-primeiro-documento.tex
```
