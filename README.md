# Tens IA? — vídeos (ramo `media`)

Ramo órfão só com os MP4 dos episódios, fora do Netlify (cada deploy do site gasta créditos).
O Buffer usa o URL do jsDelivr, fixado ao commit para não apanhar a cache do ramo:

    https://cdn.jsdelivr.net/gh/vlamarcos/Tens-IA@<commit>/v/epN-<hex>.mp4

- Nome: `v/epN-<6 primeiros hex do md5>.mp4`.
- Limites do jsDelivr: 20 MB por ficheiro; manter o ramo pequeno (apagar vídeos já publicados há mais de uma semana).
- `netlify.toml` com `ignore = "exit 0"`: o Netlify nunca faz deploy deste ramo.
