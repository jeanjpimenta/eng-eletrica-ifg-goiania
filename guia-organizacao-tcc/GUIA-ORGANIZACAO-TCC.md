# Guia Prático: Como Organizar um TCC em LaTeX (IFG Goiânia)

Este guia explica como estruturar um Trabalho de Conclusão de Curso (TCC), Pré-Projeto de Iniciação Científica (IC) ou Relatório utilizando o modelo `modelo-eletrica-ifg` (baseado na `classe-ifg`).

---

## 1. Estrutura Recomendada de Pastas

Manter o projeto dividido em pastas evita um arquivo único gigante com milhares de linhas, facilita a revisão com o(a) orientador(a) e permite usar controle de versão (Git) sem conflitos.

```text
meu-tcc-eletrica/
├── meu-tcc.tex              # Arquivo mestre (configurações, dados e ordem dos capítulos)
├── ficha.pdf                # Ficha catalográfica oficial (versão final)
├── termo.pdf                # Termo de autorização ReDi-IFG (versão final)
├── aprovacao.pdf            # Folha de aprovação assinada (somente após a defesa)
├── .gitignore               # Ignora arquivos temporários de compilação
│
├── formatacao/              # Motor da classe-ifg e estilos ABNT (NÃO EDITAR)
│   ├── classe-ifg.cls
│   ├── abntex2-alf.bst
│   └── ...
│
├── pre/                     # Elementos pré-textuais editáveis
│   ├── preDedicatoria.tex
│   ├── preAgradecimentos.tex
│   ├── preEpigrafe.tex
│   ├── preResumo.tex
│   ├── preAbstract.tex
│   ├── preBanca.tex
│   └── preSimbolos.tex
│
├── tex/                     # Capítulos do corpo do trabalho
│   ├── 01-introducao.tex
│   ├── 02-fundamentacao.tex
│   ├── 03-metodologia.tex
│   ├── 04-resultados.tex
│   └── 05-conclusao.tex
│
├── fig/                     # Imagens (.png, .jpg, .pdf) e desenhos vetoriais (.tikz)
│   ├── diagrama-sistema.pdf
│   ├── foto-bancada.jpg
│   └── circuito-buck.tikz
│
├── prog/                    # Códigos-fonte externos (Python, MATLAB, C) importados no texto
│   └── simulacao_fluxo.py
│
├── bib/                     # Base de referências bibliográficas
│   └── bibliografia.bib
│
├── apendices/               # Materiais produzidos POR VOCÊ (questionários, códigos longos)
│   └── apendI.tex
│
└── anexos/                  # Materiais produzidos POR TERCEIROS (datasheets, normas, manuais)
    └── anexoI.tex
```

---

## 2. O que Colocar em Cada Pasta e Arquivo

### Raiz do Projeto
- **`meu-tcc.tex` (baseado em `modelo-eletrica.tex`):** é o "maestro" do documento. Nele você define:
  - Tipo de documento (`[preprojetot]`, `[qualificacaot]`, `[tcc]` ou `[relatorio]`);
  - Seus dados (autor, título, subtítulo, curso, câmpus, data, orientador);
  - Quais listas automáticas gerar em `\tabelas[fig,tab,qua,alg,cod,sig,sim]`;
  - A ordem em que os capítulos da pasta `tex/` são incluídos com `\input{./tex/...}`.
- **`ficha.pdf`, `termo.pdf` e `aprovacao.pdf`:** só são usados na **versão final pós-defesa** do TCC.
  - Durante a qualificação ou escrita inicial, **não comente** `\ficha`, `\termo` ou `\aprovacao` no `.tex` — a própria classe oculta o que não se aplica.

### `formatacao/` (Não editar)
Contém a classe `classe-ifg.cls` e os arquivos de formatação ABNT. Mantenha intacta para não quebrar o padrão institucional do IFG.

### `pre/` (Elementos Pré-Textuais)
- **`preResumo.tex` e `preAbstract.tex`:** resumo em português (com `\chaves{...}`) e em inglês (com `\keys{...}` e título traduzido). *Regra da classe:* não deixe linha em branco logo após `\begin{resumo}` ou `\begin{abstract}{...}`.
- **`preBanca.tex`:** nomes e instituições dos membros da banca (`\membro{...}{...}` ou `\membra{...}{...}`). Usado antes da defesa para gerar a folha de assinatura.
- **`preDedicatoria.tex`, `preAgradecimentos.tex`, `preEpigrafe.tex`:** textos opcionais para a versão final.
- **`preSimbolos.tex`:** lista manual de símbolos matemáticos, caso utilize `\tabelas[...,sim]`.

### `tex/` (Corpo do Trabalho)
Cada capítulo deve ficar em um arquivo `.tex` próprio, numerado em ordem (`01-`, `02-`, ...). Isso permite:
- Compilar/revisar capítulos isoladamente;
- Enviar apenas um capítulo específico para correção;
- Evitar nomes com espaços ou acentos (prefira `02-revisao-bibliografica.tex` em vez de `Cap 2 - Revisão.tex`).

### `fig/` (Figuras e Gráficos)
- **Qualidade:** para gráficos (MATLAB, Python/Matplotlib, PGFPlots) e esquemáticos (ForjaTikZ, KiCad, AutoCAD), **exporte sempre em `.pdf` vetorial** (ou `.tikz`) — nunca use print de tela borrado.
- **Fotos reais:** use `.jpg` ou `.png` em boa resolução (300 dpi).
- **Nomenclatura:** use apenas letras minúsculas, números, `-` ou `_` (ex.: `ensaio_motor_inducao.png`). **Nunca use espaços ou acentos.**

### `bib/` (Referências Bibliográficas)
- **`bibliografia.bib`:** centraliza todas as fontes (livros, artigos IEEE, normas ABNT, manuais, sites).
- **Como preencher rápido:** busque o trabalho no **Google Scholar** ou **IEEE Xplore**, clique em **Citar → BibTeX** e cole a entrada no `.bib`.
- Só aparecem na seção *Referências* os itens que você realmente citou no texto via `\cite{chave}` ou `\citeonline{chave}`.

### `apendices/` vs. `anexos/` (Diferença na ABNT)
- **Apêndices (`apendices/`):** documentos ou textos elaborados **pelo próprio autor** para complementar o trabalho (ex.: código completo de simulação, memorial de cálculo extenso, planta elétrica desenhada por você).
- **Anexos (`anexos/`):** documentos **não elaborados pelo autor** que servem de comprovação ou consulta (ex.: *datasheet* de um microcontrolador/inversor, trecho de norma técnica, parecer de comitê).

---

## 3. Convenção de Rótulos (`\label` e `\ref`)

Para nunca se perder nas referências cruzadas em documentos grandes, adote prefixos padrão:

| Elemento | Prefixo | Exemplo de `\label` | Como citar no texto |
| :--- | :--- | :--- | :--- |
| Capítulo | `cap:` | `\label{cap:metodologia}` | `Capítulo~\ref{cap:metodologia}` |
| Seção | `sec:` | `\label{sec:dimensionamento}` | `Seção~\ref{sec:dimensionamento}` |
| Figura | `fig:` | `\label{fig:circuito_buck}` | `Figura~\ref{fig:circuito_buck}` |
| Tabela | `tab:` | `\label{tab:resultados_ensaio}` | `Tabela~\ref{tab:resultados_ensaio}` |
| Equação | `eq:` | `\label{eq:potencia_complexa}` | `Equação~\eqref{eq:potencia_complexa}` |
| Código | `cod:` | `\label{cod:controle_pid}` | `Código~\ref{cod:controle_pid}` |

---

## 4. Ciclo de Vida do TCC no Modelo

1. **Início (Pré-Projeto / IC):** use `\documentclass[preprojetot]{formatacao/classe-ifg}`.
2. **Qualificação:** mude para `[qualificacaot]` e preencha o `pre/preBanca.tex`.
3. **Defesa Final:** mude para `[tcc]`.
4. **Pós-Defesa (Depósito no ReDi-IFG):**
   - Aplique as correções sugeridas pela banca;
   - Envie da capa ao sumário para **`bib.goiania@ifg.edu.br`** (ou via **SUAP → Ensino → Biblioteca → Ficha Catalográfica**) solicitando a ficha oficial e substitua `ficha.pdf`;
   - Preencha e assine o termo de autorização (`termo.pdf`);
   - Substitua a folha de aprovação gerada pela versão digitalizada assinada (`aprovacao.pdf`).

---

## 5. Organização com Git (Controle de Versão)

Se usar Git/GitHub (recomendado!):
- **Versione (envie ao Git):** arquivos `.tex`, `.bib`, `.cls`, `.bst`, imagens da pasta `fig/`, scripts de `prog/` e o `.gitignore`.
- **Ignore (coloque no `.gitignore`):** arquivos temporários gerados na compilação (`*.aux`, `*.log`, `*.toc`, `*.out`, `*.bbl`, `*.blg`, `*.nlo`, `*.nls`, `*.synctex.gz`) e arquivos de workspace da IDE (`*.code-workspace`, `.vscode/`).
