# Modelo Didático de Engenharia Elétrica — IFG Campus Goiânia

Modelo adaptado da `classe-ifg` para alunos de **Engenharia Elétrica (Departamento IV — IFG Goiânia)** elaborarem **TCC**, **Iniciação Científica (Pré-projeto)**, **Qualificação** e **Relatórios de Disciplina/Laboratório**.

---

## Estrutura da Pasta
- `modelo-eletrica.tex` — **Arquivo principal** (configuração de tipo de documento, metadados, listas automáticas e inclusão dos capítulos).
- `modelo-eletrica.pdf` — PDF de exemplo compilado (24 páginas).
- `formatacao/` — Classe `classe-ifg.cls` e estilos ABNT (**não é necessário editar**).
- `pre/` — Elementos pré-textuais editáveis (`preResumo.tex`, `preAbstract.tex`, `preAgradecimentos.tex`, `preDedicatoria.tex`, `preEpigrafe.tex`, `preBanca.tex`, `preSimbolos.tex`).
- `tex/` — **Capítulos do trabalho** (`01-introducao.tex`, `02-equacoes-circuitos.tex`, `03-codigos-algoritmos.tex`, `04-conclusao.tex`).
- `fig/` — Imagens e arquivos `.tikz`.
- `bib/bibliografia.bib` — Base de referências no formato BibTeX (formatadas automaticamente em ABNT).
- `ficha.tex` e `ficha.pdf` — Modelo ilustrativo de ficha catalográfica (veja o aviso abaixo).
- `termo.pdf` — Termo de autorização para o repositório digital (ReDi-IFG).
- `texnames.sty` — Pacote auxiliar exigido pela `classe-ifg.cls`.

> **Guia completo:** veja também o [Guia de Organização de TCC](../guia-organizacao-tcc/GUIA-ORGANIZACAO-TCC.md) (e sua versão em PDF na mesma pasta) para detalhes sobre o que colocar em cada pasta, diferença entre Apêndices e Anexos, convenção de `\label` e fluxo até o depósito final.

---

## Como Usar
1. **Escolha o tipo de documento** na linha `\documentclass[...]{formatacao/classe-ifg}` em `modelo-eletrica.tex`:
   - `[tcc]` — Trabalho de Conclusão de Curso
   - `[qualificacaot]` — Qualificação de TCC
   - `[preprojetot]` — Pré-projeto de TCC ou Iniciação Científica (IC)
   - `[relatorio]` — Relatório de disciplina / laboratório (exibe `\disciplina{...}`)
2. **Preencha seus dados** (autor, título, orientador, data).
3. **Escreva seus capítulos** dentro da pasta `tex/`.
4. **Dica de edição e figuras:** você pode editar no **Overleaf**, **VS Code** (+ *LaTeX Workshop*) ou no **ForjaTeX IDE**. Para criar figuras vetoriais em TikZ com facilidade, utilize o **ForjaTikZ**.

---

## O que Instalar e Como Compilar Localmente
1. Instale o [MiKTeX](https://miktex.org/download) (Windows) marcando *"Always install missing packages on-the-fly"* ou o [TeX Live](https://tug.org/texlive) (Linux/macOS).
2. No MiKTeX Console, atualize a base de pacotes (*Check for updates*) e garanta que `nameref` e `nomencl` estejam instalados.
3. **Sequência de compilação** (para atualizar referências ABNT, siglas e sumário):
   ```bash
   pdflatex -shell-escape modelo-eletrica.tex
   bibtex modelo-eletrica
   makeindex -s nomencl.ist -o modelo-eletrica.nls modelo-eletrica.nlo
   pdflatex -shell-escape modelo-eletrica.tex
   pdflatex -shell-escape modelo-eletrica.tex
   ```

> **Sobre a Ficha Catalográfica (`ficha.pdf`):** na entrega final do TCC, após a defesa e correções, encaminhe da capa ao sumário para `bib.goiania@ifg.edu.br` (ou solicite via SUAP → Ensino → Biblioteca → Ficha Catalográfica) e substitua `ficha.pdf` pelo arquivo oficial emitido pela Biblioteca do IFG.
