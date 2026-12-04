# Detetive do Rótulo

Aponte a câmera do celular para a tabela nutricional e veja, ao lado dela, três potinhos 3D (Açúcar, Sal e Óleo) enchendo de acordo com o que está escrito no rótulo.

- **100% gratuito e local**: sem API de IA e sem chave. A leitura (OCR) é feita no próprio navegador com [Tesseract.js](https://tesseract.projectnaptha.com/) em português. Os dados do idioma são baixados uma vez e ficam no cache.
- **Realidade aumentada (WebAR)**: [Three.js](https://threejs.org/) desenha os recipientes transparentes por cima do vídeo da câmera.
  - Açúcar: cheio com 50 g · Sal: cheio com 2.000 mg de sódio (≈ 5 g de sal) · Óleo: cheio com 50 g de gorduras totais.
- **Extração por Regex**: "Açúcares totais"/"Açúcares" (g), "Sódio" (mg) e "Gorduras totais" (g), entendendo o formato novo da ANVISA (100 g | porção | %VD) e o antigo (porção | %VD), vírgula decimal, acentos e trocas comuns do OCR (O→0, l→1).
- **Ajuste manual**: três campos para corrigir os valores quando há reflexo ou curvatura na embalagem.

## Como testar no celular

A câmera só funciona em `https://`. O jeito mais fácil é o GitHub Pages:

1. No repositório: **Settings → Pages → Branch: `main` / root → Save**.
2. Abra `https://<seu-usuario>.github.io/detetive_do_rotulo/` no celular.
3. Toque em **Abrir câmera**, permita o acesso, enquadre a tabela e toque em **Ler tabela**.

No computador dá para testar com qualquer servidor local (ex.: `npx serve`) em `http://localhost`.
