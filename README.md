
# I <3 U tube

Mini-web per recomanar vídeos de YouTube a l'atzar. Cada cop que recarregues **recomanacio.html**, veus un vídeo diferent (enllaç, miniatura, títol i canal).

## Estructura
```
i-love-u-tube/
├─ index.html            -> Portada amb el botó
├─ recomanacio.html      -> Pàgina de recomanació
├─ script.js             -> Lògica per carregar i mostrar vídeos
├─ data/
│  └─ videos.json        -> La teva llista de vídeos
└─ assets/
   └─ favicon.svg
```

## Com afegir la teva llista de 46 vídeos
Edita `data/videos.json` i posa-hi els teus elements amb aquest format (no cal foto; la miniatura es genera automàticament a partir de l'URL):

```json
[
  { "title": "Nom del vídeo 1", "channel": "Nom del canal 1", "url": "https://www.youtube.com/watch?v=XXXXXXXXXXX" },
  { "title": "Nom del vídeo 2", "channel": "Nom del canal 2", "url": "https://youtu.be/YYYYYYYYYYY" }
]
```

> **Opcional:** si vols forçar una imatge específica, afegeix el camp `"image": "ruta/o/url/de/la/imatge.jpg"` a qualsevol element.

## Publicar a GitHub Pages
1. Crea un repositori a GitHub (per exemple: `i-love-u-tube`).  
2. Puja tots els fitxers d'aquest projecte a la branca `main` (arrel del repo).  
3. A **Settings → Pages**, a *Build and deployment*, tria **Source: Deploy from a branch** i **Branch: main / root**. Desa.
4. L'URL serà semblant a `https://<el-teu-usuari>.github.io/i-love-u-tube/` (o `https://<el-teu-usuari>.github.io/` si uses un repo *username.github.io*).
5. Prova-ho obrint `https://<...>/recomanacio.html` i recarregant la pàgina.

## Personalització
- Textos i estils es poden canviar directament a `index.html` i `recomanacio.html`.
- El botó **"Un altre!"** canvia la recomanació sense recarregar.
- El títol del lloc ja és *I <3 U tube*. Si vols un emoji al favicon, canvia `assets/favicon.svg`.

---

Made with ❤️
