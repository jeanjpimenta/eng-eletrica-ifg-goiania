# Exemplos Práticos para Engenharia Elétrica em LaTeX

Esta pasta reúne códigos `.tex` autocontidos (e seus PDFs compilados) com os principais elementos que estudantes de Engenharia Elétrica utilizam em **TCC**, **Iniciação Científica** e **Relatórios de Laboratório**.

---

## Arquivos Disponíveis

| Arquivo | O que contém | Pacotes principais |
| :--- | :--- | :--- |
| `circuitos-circuitikz.tex` | Circuito RLC série, AmpOp inversor, Retificador em ponte completa (Graetz) e circuito lógico digital | `circuitikz` |
| `graficos-pgfplots-bode.tex` | Diagrama de Bode em escala logarítmica e ondas senoidais trifásicas ($120^\circ$) | `pgfplots` |
| `diagramas-controle-fasores.tex` | Diagrama de blocos de controle PID em malha fechada, triângulo de potências e diagrama fasorial | `tikz` |
| `siunitx-e-equacoes.tex` | Unidades no SI (`\qty`, `\ang`), tabela com alinhamento decimal (`S`) e equações clássicas | `siunitx`, `amsmath`, `booktabs` |
| `carta-smith-e-polar.tex` | **Carta de Smith** normalizada ($Z_0 = 50\,\Omega$) e **Diagrama Polar** de irradiação de antenas | `pgfplots` (`smithchart`, `polar`) |

---

## Como Usar no Seu Trabalho (`modelo-eletrica-ifg`)
1. Copie o bloco `\begin{figure} ... \end{figure}` (ou equação) desejado para dentro de um capítulo na pasta `tex/` do `modelo-eletrica-ifg`.
2. Garanta que o pacote correspondente (`\usepackage{circuitikz}`, `\usepackage{pgfplots}`, `\usepackage{siunitx}`) esteja carregado no preâmbulo do seu `modelo-eletrica.tex`.
3. **Dica:** para desenhar novos circuitos ou diagramas TikZ de forma visual, experimente o **ForjaTikZ**.

## Como Compilar Localmente
```bash
pdflatex circuitos-circuitikz.tex
```
*(Todos os pacotes utilizados já vêm no TeX Live e são instalados automaticamente pelo MiKTeX.)*
