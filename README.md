# 🟡 Cubo 3D Interativo — Three.js

Cena 3D interativa renderizada com [Three.js](https://threejs.org/), exibindo um cubo amarelo posicionado sobre uma mesa de vidro em um ambiente de sala fechada com iluminação realista.

![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=flat&logo=three.js)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)

---

## 📋 Descrição

Aplicação web que demonstra os conceitos fundamentais de renderização 3D através de uma cena completa e interativa. O projeto inclui um cubo 3D, uma mesa estilo Eames com tampo de vidro e pernas de madeira, uma sala fechada com piso e paredes, e uma luminária de teto que justifica as sombras projetadas na cena.

A estrutura segue os três pilares de qualquer cena Three.js:

- **Cena (`Scene`)** — container que agrupa todos os objetos, luzes e câmeras
- **Câmera Perspectiva (`PerspectiveCamera`)** — simula a visão humana com profundidade real
- **Renderizador WebGL (`WebGLRenderer`)** — converte a cena 3D em pixels na tela

---

## 🚀 Execução

### Opção 1 — Abrir diretamente no navegador

```bash
# Clone o repositório
git clone https://github.com/Lucas-Patricio/projeto-cubo.git

cd projeto-cubo

# Abra o arquivo no navegador
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

### Opção 2 — Servidor local (recomendado)

```bash
# Com Python 3
python3 -m http.server 8080

# Com Node.js
npx serve .

# Acesse em: http://localhost:8080
```

> Não há instalação de dependências — o Three.js é carregado via CDN automaticamente.

---

## 🎮 Controles de Câmera

| Ação | Controle |
|------|----------|
| Rotacionar | Clique esquerdo + arrastar |
| Zoom | Scroll do mouse |
| Mover câmera (pan) | W / A / S / D |

---

## 🏛️ Elementos da Cena

### Cubo
Cubo amarelo (`BoxGeometry 2x2x2`) com material `MeshStandardMaterial`, wireframe nas arestas e sombra projetada sobre o tampo da mesa.

### Mesa estilo Eames
Inspirada no design clássico Eames DSW:
- **Tampo** — vidro fino e transparente (`MeshPhysicalMaterial` com `transmission`)
- **Pernas** — cilíndricas inclinadas em madeira clara, abertas para os cantos
- **Estrutura** — varetas metálicas pretas cruzadas em X entre as pernas

### Sala
Ambiente interno fechado com 4 paredes, teto e piso de parquet claro. Todas as superfícies recebem sombras.

### Luminária de teto
Modelo 3D composto por cúpula metálica, aro cromado, cabo e disco de fixação. Posicionada exatamente na origem da luz direcional principal, tornando as sombras visualmente coerentes com a fonte luminosa.

---

## 💡 Iluminação

A cena usa três fontes de luz:

- **`AmbientLight`** — iluminação base uniforme em toda a cena, evita faces completamente negras
- **`DirectionalLight` principal** — simula a luminária de teto, é a responsável pelas sombras (`castShadow`)
- **`DirectionalLight` de janela** — tom azulado frio vindo da lateral, simula luz do dia
- **`DirectionalLight` de preenchimento** — suaviza sombras duras nas faces inferiores dos objetos

---

## 📐 Câmera e Perspectiva

```js
const camera = new THREE.PerspectiveCamera(
  60,                                       // FOV — campo de visão vertical em graus
  window.innerWidth / window.innerHeight,   // Aspect Ratio — proporção da janela
  0.1,                                      // Near plane — plano de corte próximo
  100                                       // Far plane — plano de corte distante
);
```

A câmera perspectiva faz com que objetos mais distantes pareçam menores, criando ilusão de profundidade. Diferente da `OrthographicCamera` (projeção paralela), ela é essencial para percepção realista de cenas 3D.

A câmera é controlada por coordenadas esféricas — ao arrastar o mouse, os ângulos `theta` (horizontal) e `phi` (vertical) são atualizados e a posição cartesiana da câmera é recalculada, sempre apontando para o ponto-alvo (`target`).

### Responsividade

```js
window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth, window.innerHeight);
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
});
```

---

## 🏗️ Estrutura do Projeto

```
threejs-cube/
├── index.html   # Aplicação completa (HTML + CSS + JS em arquivo único)
└── README.md    # Documentação
```

---

## 🛠️ Tecnologias

- [Three.js r128](https://threejs.org/) — renderização 3D via WebGL
- HTML5 + CSS3 + JavaScript ES6+
- WebGL (via Three.js)

---

## 📚 Conceitos Demonstrados

- ✅ Estrutura de cena 3D (Scene, Camera, Renderer)
- ✅ Projeção em perspectiva com `PerspectiveCamera`
- ✅ Geometria 3D com `BoxGeometry` e `CylinderGeometry`
- ✅ Materiais físicos (`MeshStandardMaterial`, `MeshPhysicalMaterial`)
- ✅ Vidro com transmissão e reflexo (`transmission`, `reflectivity`)
- ✅ Texturas procedurais com Canvas API
- ✅ Sistema de iluminação com múltiplas fontes (`AmbientLight`, `DirectionalLight`)
- ✅ Sombras (`castShadow`, `receiveShadow`, `PCFSoftShadowMap`)
- ✅ Controles orbitais de câmera (rotação, zoom, pan com WASD)
- ✅ Responsividade ao redimensionamento da janela
- ✅ Loop de animação com `requestAnimationFrame`
