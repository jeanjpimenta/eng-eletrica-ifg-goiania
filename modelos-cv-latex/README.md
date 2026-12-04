# Modelos de Currículos (CVs) em LaTeX — Engenharia Elétrica (IFG)

Esta pasta reúne **5 modelos prontos de currículos** voltados para estudantes de Engenharia Elétrica, todos autocontidos e compiláveis diretamente com `pdflatex` (sem necessidade de instalar classes externas complexas).

---

## Qual Modelo Escolher?

| Arquivo `.tex` | Estilo | Melhor indicação de uso |
| :--- | :--- | :--- |
| `cv-engenharia-ats.tex` | Coluna única minimalista (estilo *Jake's Resume*) | Vagas online (Gupy, LinkedIn) com leitura automática por sistemas **ATS** |
| `cv-moderno-sidebar.tex` | Duas colunas com barra lateral e barras de nível (sem foto) | Feiras de estágio, portfólio e envio por e-mail para gestores |
| `cv-academico-ic.tex` | Acadêmico clássico (com Lattes, ORCID e publicações) | Editais de Iniciação Científica (PIBIC/PIBITI), mestrado e bolsas |
| `cv-twentysecond-foto.tex` | Infográfico moderno com **foto circular** e barra lateral (inspirado no *TwentySecondCV*) | Contato direto com recrutadores, networking e envio por e-mail |
| `cv-executivo-foto.tex` | Executivo elegante com **foto arredondada** e tags de habilidades (inspirado no *AltaCV*) | Vagas de engenharia, consultoria e apresentações profissionais |

> **Dica importante sobre currículos com foto:** sistemas automáticos de triagem (ATS) de grandes portais de vagas podem ter dificuldade para ler currículos com barras laterais ou fotos. Para esses portais, prefira `cv-engenharia-ats.tex`. Use os modelos com foto/sidebar ao enviar diretamente por e-mail ou em contato presencial.

---

## O que Instalar e Como Compilar
- **Nuvem (sem instalar nada):** envie o arquivo `.tex` escolhido (e `foto-perfil.jpg`, se usar os modelos com foto) para o [Overleaf](https://www.overleaf.com).
- **Local:** instale o [MiKTeX](https://miktex.org/download) (Windows) ou [TeX Live](https://tug.org/texlive) (Linux/macOS), e edite no **ForjaTeX IDE** ou **VS Code** (+ *LaTeX Workshop*).
- **Compilação no terminal:**
  ```bash
  pdflatex cv-engenharia-ats.tex
  ```
- **Para trocar a foto:** substitua o arquivo `foto-perfil.jpg` na mesma pasta pela sua foto (preferencialmente quadrada, `1:1`).
