# Tens IA?

Site da série animada **Tens IA?**: Pai vs Filho discutem inteligência artificial, e a IA lá de casa nem sempre acerta.

- TikTok: [@tens.ia](https://www.tiktok.com/@tens.ia)
- Instagram: [@tens.ia.br.pt](https://www.instagram.com/tens.ia.br.pt/)
- YouTube: [@tensia_pt](https://www.youtube.com/@tensia_pt)

Site estático (HTML + imagens), publicado no Netlify a partir deste repositório. Para acrescentar um episódio: imagem em `img/epN.jpg` e uma linha no array `EPS` do `index.html`.

Vídeos: **não** vão para este ramo. Ficam no ramo `media` (`v/epN-<hex>.mp4`) e o Buffer usa o jsDelivr
(`https://cdn.jsdelivr.net/gh/vlamarcos/Tens-IA@<commit do media>/v/…`). O `netlify.toml` faz o Netlify saltar o deploy
quando nada do site (`index.html`, `img/`, `robots.txt`) mudou.
