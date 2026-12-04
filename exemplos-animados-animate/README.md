# Exemplos Animados em PDF com `animate` — Engenharia Elétrica

Esta pasta contém gráficos animados gerados diretamente em LaTeX usando o pacote `animate` + `TikZ`.

## Arquivos Disponíveis
- **`animacao-fasor-senoide.tex` / `.pdf`** — Fasor girando no círculo unitário à esquerda projetando a onda senoidal $v(t) = V_p \sin(\omega t)$ no tempo à direita (25 quadros).
- **`animacao-carga-capacitor-rc.tex` / `.pdf`** — Evolução temporal da tensão de carga em um capacitor $RC$ ($v_C(t) = V_0(1 - e^{-t/\tau})$) de $0$ a $5\tau$, com leitura instantânea em porcentagem.
- **`animacao-campo-girante-trifasico.tex` / `.pdf`** — *(Máquinas Elétricas)* 3 campos pulsantes defasados de $120^\circ$ gerando um campo magnético resultante de amplitude constante ($1{,}5\,B_m$) girando $360^\circ$.
- **`animacao-sintese-fourier-onda-quadrada.tex` / `.pdf`** — *(Sinais / Qualidade de Energia)* Soma progressiva dos harmônicos ímpares ($1^\circ$ ao $19^\circ$) convergindo para a onda quadrada ideal (com fenômeno de Gibbs).
- **`animacao-carta-smith-e-polar.tex` / `.pdf`** — *(Eletromagnetismo / Antenas)* Carta de Smith com deslocamento em SWR constante ($|\Gamma|=0{,}5$) e varredura polar de feixe diretivo (*beamforming*).

---

## Como Visualizar a Animação
> **Importante:** animações do pacote `animate` utilizam JavaScript embutido no PDF.
> - Para assistir à animação com os botões *Play / Pause*, abra o PDF no **PdfCraft**, **Adobe Acrobat Reader** (Windows/macOS) ou **Okular** (Linux).
> - Visualizadores de navegador (Chrome, Edge, Firefox) e o preview integrado do VS Code exibem apenas o primeiro quadro estático.

## Como Compilar
```bash
pdflatex animacao-fasor-senoide.tex
pdflatex animacao-carga-capacitor-rc.tex
```
*(Requer 1 ou 2 passagens com `pdflatex` e o pacote `animate` instalado.)*
