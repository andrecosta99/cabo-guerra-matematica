# 🎯 Cabo de Guerra: Matemática

> Jogo educativo multijogador para praticar operações matemáticas — feito com IA, código e lógica funcional.

[![Licença CC BY 4.0](https://img.shields.io/badge/Licen%C3%A7a-CC%20BY%204.0-lightblue.svg)](https://creativecommons.org/licenses/by/4.0/deed.pt)
[![HTML/CSS/JS](https://img.shields.io/badge/Tech-HTML%20%7C%20CSS%20%7C%20JS-orange.svg)](#)
[![Sem dependências](https://img.shields.io/badge/Dependências-nenhuma-green.svg)](#)

---

## 🎮 Jogar Online

👉 **[Jogar agora](https://cabo-guerra-matematica.netlify.app)**

---

## 📸 Como é

Dois jogadores competem lado a lado — cada um resolve operações matemáticas no seu teclado numérico. A cada resposta certa, a equipa puxa o cabo de guerra e aproxima-se da vitória.

```
┌─────────────────────────────────────────────────────┐
│              [Timer]                                │
│  ┌─── Cena do Cabo de Guerra ──────────────────┐   │
│  │  🔵🔵🔵 ════════════════════════════ 🔴🔴🔴 │   │
│  └─────────────────────────────────────────────┘   │
│  ┌─────────────┐              ┌─────────────┐      │
│  │  Equipa 1   │              │  Equipa 2   │      │
│  │  7 + 8 = ?  │              │  15 - 6 = ? │      │
│  │  [1][2][3]  │              │  [1][2][3]  │      │
│  │  [4][5][6]  │              │  [4][5][6]  │      │
│  │  [7][8][9]  │              │  [7][8][9]  │      │
│  │  [←][0][✓] │              │  [←][0][✓] │      │
│  └─────────────┘              └─────────────┘      │
└─────────────────────────────────────────────────────┘
```

---

## ✨ Funcionalidades

- **2 jogadores** no mesmo ecrã — teclado separado para cada equipa
- **Operações**: soma, subtração, multiplicação, divisão ou mistura aleatória
- **3 níveis** de dificuldade (0–10, 0–50, 0–100)
- **Timer** configurável (60s / 90s / 120s) ou modo treino sem limite
- **Pontos** para vencer: 5, 10, 15 ou 20
- **3 idiomas**: Português, English, Français
- **Efeitos sonoros** via Web Audio API (sem ficheiros externos)
- **Animações** SVG — personagens puxam a corda em tempo real
- **Mobile landscape** — otimizado para dois jogadores num telemóvel deitado
- **Sem dependências** — um único ficheiro HTML + CSS + JS

---

## 🕹️ Como Jogar

| Ação | Equipa 1 (Azul) | Equipa 2 (Vermelha) |
|------|-----------------|---------------------|
| Inserir dígito | Teclas numéricas `1–9`, `0` | Numpad `1–9`, `0` |
| Apagar | `Backspace` | `Delete` / `Numpad .` |
| Confirmar | `Enter` | `Numpad Enter` |

Em **telemóvel**, cada jogador usa o seu lado do ecrã com os botões no toque.

---

## 📦 Instalar e Personalizar

Não precisas de servidor, build tool nem framework. Basta:

```bash
# 1. Clona o repositório
git clone https://github.com/andrecosta99/cabo-guerra-matematica.git

# 2. Abre o ficheiro
open index.html   # macOS
start index.html  # Windows
```

Ou arrasta `index.html` para o browser — funciona offline.

### Publicar gratuitamente
1. Vai a [netlify.com](https://netlify.com)
2. Arrasta a pasta do projeto para o painel Netlify
3. Escolhe um subdomínio personalizado — online em segundos

---

## 🛠️ Como Foi Criado

Este jogo foi desenvolvido com IA de forma totalmente funcional em poucos passos:

> *"Comecei por pedir ao [Perplexity](https://perplexity.ai) para gerar um prompt detalhado. Depois coloquei esse prompt no [Claude Code](https://www.anthropic.com/claude-code) que criou a aplicação completa. Fiz deploy no [Netlify](https://netlify.com) e estava online em minutos."*
>
> — André Bacêlo e Costa

**Stack técnico:**
- `HTML5 + CSS3 + JavaScript` puro — zero dependências
- SVG animado com personagens únicos e kabelo de guerra dinâmico
- Web Audio API para sons procedurais (sem ficheiros de áudio)
- CSS custom properties, flexbox, media queries
- `localStorage` para guardar as configurações entre sessões
- Teclado duplo: teclas numéricas (Equipa 1) + numpad (Equipa 2)

**O processo:**
1. Prompt gerado com Perplexity AI
2. Código gerado e iterado com Claude (claude.ai / Claude Code)
3. Deploy automático no Netlify
4. Personalizações e melhorias incrementais com Claude Code

> Este projeto demonstra que professores e formadores têm hoje autonomia para criar ferramentas pedagógicas de alto nível — sem necessidade de programar do zero.

---

## 📂 Estrutura

```
cabo-guerra-matematica/
├── index.html   # Estrutura HTML + SVG dos personagens
├── styles.css   # Todo o design, animações e responsividade
├── game.js      # Lógica do jogo, i18n, sons, timer
└── README.md    # Este ficheiro
```

---

## 🎨 Personalizar

| O que mudar | Onde |
|-------------|------|
| Operações disponíveis | `game.js` → função `generateQuestion()` |
| Cores das equipas | `styles.css` → variáveis `--blue`, `--red` |
| Personagens SVG | `index.html` → `#tug-group` |
| Adicionar idioma | `game.js` → objeto `translations` |
| Foto do autor | `index.html` → `<img id="author-photo" src="URL_DA_FOTO">` |

---

## 📄 Licença

**[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.pt)**

✅ Podes usar, copiar, adaptar e redistribuir — mesmo para fins comerciais
✅ Podes modificar e criar versões derivadas
⚠️ Deves dar crédito ao autor original: **André Bacêlo e Costa / SuperHumano AI**

---

## 👤 Autor

**André Bacêlo e Costa**
Formador e Consultor em Inteligência Artificial e Análise de Dados
Fundador [SuperHumano AI](https://superhumano.ai) · Professor Universitário

[![Website](https://img.shields.io/badge/🌐-andrebacelocosta.com-blue)](https://www.andrebacelocosta.com)
[![SuperHumano AI](https://img.shields.io/badge/🤖-SuperHumano%20AI-blueviolet)](https://superhumano.ai)
[![LinkedIn](https://img.shields.io/badge/💼-LinkedIn-0077B5)](https://www.linkedin.com/in/andrecosta)

---

*Feito com ❤️, IA e vontade de tornar a educação mais envolvente.*
