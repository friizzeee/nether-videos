# nether-videos

Le 2e site GitHub Pages du site nether : il sert les vidéos trop lourdes pour le site principal
(GitHub Pages limite chaque site à 1 Go), à la même adresse : `https://friizzeee.github.io/nether-videos/…`.
Le site principal les appelle par `/nether-videos/<fichier>` (voir `src/data/portfolio.ts` du site).

Les vidéos ne sont **pas** dans ce dépôt (GitHub refuse les fichiers de plus de 100 Mo) : elles sont rangées dans
la release **`videos`**. Le workflow `.github/workflows/pages.yml` les télécharge et publie le tout sur GitHub Pages.

## Mettre une vidéo à jour

Les fichiers sont faits par `site/tools/videos/encode_nainspeed.sh` dans `site/public/nether-videos/`
(copie locale, ignorée par le git du site : `npm run dev` les sert à la même adresse qu'en ligne).

```sh
cd ../site/public/nether-videos
gh release upload videos nainspeed-best-of-1080p60.mp4 --clobber -R friizzeee/nether-videos
gh workflow run pages.yml -R friizzeee/nether-videos      # republie (environ 2 minutes)
```

## Contenu (30/11/2026)

| Fichier | Quoi |
|---|---|
| `nainspeed-best-of-1080p60.mp4` | Best Of NainSpeed, 1080p à 60 i/s, AV1 |
| `nainspeed-best-of-720p60.mp4` | Le même en 720p60, H.264 : téléphones, connexions lentes, navigateurs sans AV1 |
| `nainspeed-short-{souris,asmr,one-bind}-1080p60.mp4` | Les 3 shorts en 1080 × 1920 à 60 i/s, AV1 |
| `nainspeed-short-{souris,asmr,one-bind}-720p60.mp4` | Les mêmes en 720 × 1280, H.264 |
