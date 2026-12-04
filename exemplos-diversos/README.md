# Exemplos Diversos — 65 Demonstrações Multidisciplinares em LaTeX

Esta pasta contém um arquivo único (`versatilidade-latex.tex` / `.pdf`) com **65 exemplos práticos** divididos em 7 grandes áreas (com sumário clicável):

1. **Ciências Exatas e Computação (1–10):** Teoremas (`amsthm`), Matrizes, Integrais Polares, Triângulo de Pascal + Binômio de Newton, Árvore Binária, Autômato Finito (`automata`), Grafos, Pseudocódigo, Distribuição Normal e Regressão Linear.
2. **Física, Química e Engenharias (11–20):** Dirac + Plano Inclinado, Diagrama de Feynman, Lente Convergente, Ciclo de Carnot, Estequiometria, Anel Benzênico, Viga Biapoiada, Ponte de Wheatstone (`CircuiTikZ`), Controle Subamortecido e Órbita de Kepler.
3. **Ciências Biológicas e Saúde (21–30):** Quadro de Punnett, Dogma Central, Pirâmide Trófica, ECG (P–QRS–T), Potencial de Ação, Farmacologia, Curva Bacteriana, Cladograma, IMC (OMS) e Modelo SIR.
4. **Ciências Humanas, Sociais e Educação (31–40):** Linha do Tempo, Rosa dos Ventos, Pirâmide Etária, Tabela-Verdade, Pirâmide de Maslow, Estímulo–Resposta, Taxonomia de Bloom, Carbono-14, Hemiciclo Parlamentar e Ficha AACR2.
5. **Linguística, Artes, Música e Jogos (41–50):** Árvore Sintática, Glosa Interlinear, Texto Bilíngue (`paracol`), Triângulo Vocálico, Soneto, Roteiro Teatral, Pauta Musical, Letra Cifrada, Tabuleiro de Xadrez e Dilema do Prisioneiro.
6. **Direito, Economia, Gestão e Comunicação (51–60):** Artigos/Incisos, Fluxograma Processual, Juros/VPL, Oferta $\times$ Demanda, Balanço Patrimonial, Gantt, Ishikawa, Matriz SWOT, Funil de Marketing e Receita.
7. **Física Nuclear, Mecânica Quântica e Probabilidade (61–65):** Poço de Potencial Infinito ($\psi_n$ e $|\psi_n|^2$), Densidade Radial do Hidrogênio ($1s, 2s, 2p$), Tunelamento Quântico, Fissão do $^{235}\text{U}$ e Decaimento Radioativo ($t_{1/2}$).

## Como Compilar (2 passagens para o sumário)
```bash
pdflatex versatilidade-latex.tex
pdflatex versatilidade-latex.tex
```
