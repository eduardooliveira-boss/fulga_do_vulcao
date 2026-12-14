# 🌋 Volcano Escape: Corrida Maluca

Um jogo arcade estilo *pixel art* retrô desenvolvido puramente em **HTML5, CSS3 e JavaScript Vanilla**, sem dependências externas, otimizado para rodar a 60 FPS no navegador e instalável como aplicativo no celular (**PWA**).

---

## 🎮 Sobre o Jogo

Você controla um astronauta preso em um planeta vulcânico à beira de uma erupção catastrófica. Seu objetivo é percorrer **75 metros** saltando entre plataformas flutuantes sobre rios de lava até alcançar o foguete de resgate — enfrentando tempestades elétricas, terremotos e uma invasão alienígena pelo caminho!

### 🔥 Estágios da Fuga

* **Estágio 1 (0m – 24m):** A fuga começa. Domine os saltos entre plataformas normais e use as **plataformas ciano** para executar super pulos.
* **Estágio 2 (25m – 49m):** Tempestade vulcânica com raios, clarões e tremores de câmera.
* **Estágio 3 (50m – 75m):** Erupção máxima! A velocidade aumenta, vapores sobem da lava e três espécies de aliens invadem o cenário. Pule sobre a cabeça deles para derrotá-los ou desvie até o foguete.

---

## 🕹️ Controles

| Ação | Teclado (PC) | Tela Sensível ao Toque (Mobile) |
| :--- | :--- | :--- |
| **Mover para Esquerda** | `◀` ou `A` | Botão `◀` |
| **Mover para Direita** | `▶` ou `D` | Botão `▶` |
| **Pular** | `▲`, `W` ou `Espaço` | Botão `▲` |

> **Dica:** O jogo conta com *Coyote Time* (tolerância de milissegundos ao sair da borda da plataforma) e permite pular na cabeça dos aliens para eliminá-los.

---

## 📱 Como Instalar no Celular (PWA / Offline)

O jogo funciona como um **Progressive Web App (PWA)**, rodando em tela cheia e **100% offline** após o primeiro acesso:

1. Acesse o link do jogo publicado no **GitHub Pages**.
2. **Android (Chrome / Edge):** Toque no botão **`📲 INSTALAR APP NO CELULAR`** na tela inicial do jogo (ou abra o menu `⋮` do navegador > *Instalar aplicativo*).
3. **iOS / iPhone (Safari):** Toque no ícone de **Compartilhar** (`↑`) na barra inferior e selecione **Adicionar à Tela de Início**.

---

## ✨ Recursos Técnicos

* **Zero Dependências / Zero Assets Externos:** Todos os sprites (astronauta, foguete, discos voadores e aliens) são desenhados via CSS puro.
* **Sintetizador de Áudio Retro (Web Audio API):** Efeitos sonoros gerados em tempo real via código, sem necessidade de arquivos `.mp3` ou `.wav`.
* **Renderização Acelerada por GPU:** Uso de `transform: translate3d()` e normalização por `deltaTime` para manter a física consistente em telas de 60Hz, 120Hz ou 144Hz.
* **Persistência Local:** Recorde de distância salvo automaticamente via `localStorage`.

---

## 📂 Estrutura do Repositório

```text
├── index.html      # Código completo do jogo (estrutura, estilos pixel art e engine)
├── manifest.json   # Configurações de instalação PWA e ícone vetorial
├── sw.js           # Service Worker para cache e funcionamento offline
└── README.md       # Documentação do projeto
```

---

## 🚀 Como Publicar no GitHub Pages

1. Faça o upload dos arquivos `index.html`, `manifest.json` e `sw.js` na raiz do seu repositório.
2. Vá em **Settings** > **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**, escolha a branch `main` (pasta `/root`) e clique em **Save**.
4. Aguarde alguns instantes e acesse o link gerado pelo GitHub!