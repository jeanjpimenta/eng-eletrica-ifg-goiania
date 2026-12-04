# LaTeX para Engenharia Elétrica — IFG Câmpus Goiânia

Repositório de apoio para a palestra **"Domine o LaTeX na Engenharia Elétrica: TCC, Iniciação Científica e Relatórios"**, contendo modelos prontos, apresentação em Beamer e exemplos de currículos.

## Estrutura do Repositório

| Pasta | Conteúdo | Guia |
| :--- | :--- | :--- |
| `apresentacao-latex-ifg/` | Slides em Beamer (`16:9`) com identidade visual do IFG | [README da Apresentação](apresentacao-latex-ifg/README.md) |
| `modelo-eletrica-ifg/` | Modelo didático para **TCC, IC e Relatórios** baseado na `classe-ifg` | [README do Modelo IFG](modelo-eletrica-ifg/README.md) |
| `modelos-cv-latex/` | 5 modelos prontos de **Currículos (CVs)** (ATS, Sidebar, Acadêmico e com Foto) | [README dos Currículos](modelos-cv-latex/README.md) |
| `exemplos-engenharia-eletrica/` | Circuitos (`CircuiTikZ`), Bode/ondas (`pgfplots`), controle e `siunitx` | [README dos Exemplos](exemplos-engenharia-eletrica/README.md) |
| `exemplo-relatorio-lab/` | Exemplo pronto de **Relatório de Laboratório** usando `[relatorio]` em dupla | [README do Relatório](exemplo-relatorio-lab/README.md) |
| `guia-rapido-iniciantes/` | **Cola Rápida**, **Tradutor de Erros** e **Primeiro Documento** (1 pág. p/ impressão) | [README Iniciantes](guia-rapido-iniciantes/README.md) |
| `exemplos-animados-animate/` | Gráficos temporais animados em PDF (**Fasor $\rightarrow$ Senoide** e **Carga RC**) | [README Animações](exemplos-animados-animate/README.md) |
| `exemplos-diversos/` | **Versatilidade do LaTeX (65 exemplos):** Exatas, Nuclear/Quântica, Biológicas, Humanas, Artes e Direito | [README Diversos](exemplos-diversos/README.md) |
| `guia-organizacao-tcc/` | Guia completo (MD + PDF) de pastas, arquivos e ciclo de vida do TCC | [Guia de Organização](guia-organizacao-tcc/GUIA-ORGANIZACAO-TCC.md) |
| `classe-ifg-main/` | Repositório original da `classe-ifg` (referência intacta) | [README original](classe-ifg-main/README.md) |

---

## Como Começar (Resumo Rápido)

1. **Sem instalar nada (Nuvem):** compacte a pasta desejada (`modelo-eletrica-ifg` ou `modelos-cv-latex`) em `.zip` e suba no [Overleaf](https://www.overleaf.com).
2. **No seu computador (Local):**
   - **Windows:** instale o [MiKTeX](https://miktex.org/download) (marque *"Always install missing packages on-the-fly"*).
   - **Linux / macOS:** instale o [TeX Live](https://tug.org/texlive) (`sudo apt install texlive-full` no Ubuntu/Debian) ou [MacTeX](https://tug.org/mactex).
   - **Editor / IDE:** use o **[ForjaTeX IDE](https://forjatex.com.br)** (com **ForjaTikZ** para figuras) ou o **VS Code** com a extensão **LaTeX Workshop**.
3. **Clonando com Git:**
   ```bash
   git clone https://github.com/jeanjpimenta/eng-eletrica-ifg-goiania.git
   ```
   *(O arquivo `.gitignore` já está configurado para ignorar arquivos temporários de compilação e o `.code-workspace`.)*

---

## Ecossistema ForjaTeX (Recomendado)

O **[ForjaTeX App Suite](https://forjatex.com.br)** ([GitHub](https://github.com/jeanjpimenta/forjatex-suite)) é uma suíte desktop gratuita, *open-source* (GPL v3.0) e *offline-first* para Windows (`.exe` / `.msi`) e Linux (`.deb` / `.AppImage`), integrada ao MiKTeX e ao TeX Live:

- **ForjaTeX IDE:** editor LaTeX moderno com preview de PDF e SyncTeX bidirecional, estúdio visual de tabelas (`booktabs`), assistente de matrizes e fórmulas, autocomplete inteligente para `\cite` e `\label`, corretor ortográfico em português, importação direta de `.zip` do Overleaf e integração com Git.
- **ForjaTikZ:** estúdio interativo para criação visual de diagramas em **TikZ** e gráficos científicos em **PGFPlots** com exportação limpa para `.tex`.
- **ForjaBib & ForjaBeam / ForjaSlide:** ferramentas complementares para gerenciamento de referências BibTeX/ABNT e apresentações em Beamer.
