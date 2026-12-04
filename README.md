# Detetive do Rótulo

Tire uma foto da tabela nutricional e descubra quanto açúcar, sal e gordura estão escondidos dentro do alimento, em cubinhos, sachês e colherzinhas.

## Páginas

| Página | Endereço | O que é |
|---|---|---|
| **Clássica** (principal) | `/` | Lê a tabela com a IA do Google Gemini (via Cloudflare Worker). |
| **3D beta** (em testes) | `/ar/` | Sem IA e sem chave: lê a tabela no próprio celular (Tesseract.js) e mostra três potinhos 3D (Açúcar, Sal e Óleo) sobre a câmera, com Three.js. Tem campos para corrigir os valores à mão. |

No GitHub Pages: `https://yuri-yksm.github.io/detetive_do_rotulo/` (clássica) e `https://yuri-yksm.github.io/detetive_do_rotulo/ar/` (3D beta).

A câmera da versão 3D só funciona em `https://` (o GitHub Pages já é) ou em `http://localhost`.
