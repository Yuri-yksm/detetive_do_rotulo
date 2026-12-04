# Detetive do Rótulo

Tire uma foto da tabela nutricional e descubra quanto açúcar, sal e gordura estão escondidos dentro do alimento, em cubinhos, sachês e colherzinhas.

## Páginas

| Página | Endereço | O que é |
|---|---|---|
| **Clássica** (principal) | `/` | Lê a tabela com a IA do Google Gemini (via Cloudflare Worker) e mostra cubinhos, sachês e colherzinhas. |
| **3D beta** (em testes) | `/ar/` | "Foto mágica": o Gemini (pelo mesmo Worker) acha a tabela na foto e lê os valores; do lado dela caem e se empilham, em 3D (Three.js), cubinhos de açúcar, sachês de sal e gotas de óleo, com a linha do limite do dia. Sem internet ou sem limite do Gemini, lê no próprio aparelho (Tesseract.js). Tem campos para corrigir os valores à mão. |

No GitHub Pages: `https://yuri-yksm.github.io/detetive_do_rotulo/` (clássica) e `https://yuri-yksm.github.io/detetive_do_rotulo/ar/` (3D beta).

A câmera da versão 3D só funciona em `https://` (o GitHub Pages já é) ou em `http://localhost`.
