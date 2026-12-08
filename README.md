# Sitio de TMA Cuchillos (cuchillería artesanal)

Sitio estático (HTML + CSS + un poco de JS), sin frameworks ni build. Lo mantiene el agente `cm-cuchilleria`
del bot de Discord «Cerebro» desde la carpeta `~/sitios/cuchilleria`, con aprobación de Conrad.

- `index.html`: portada (fondo en fade + titular «Acero, fuego y cuero»), galería «bento», cinta, «Piezas» (se arma sola desde
  `catalogo.json`), «Del fuego a la mano» (carrusel de 5 pasos) y cierre de contacto (sin formulario por ahora).
- `css/estilo.css`: estilo oscuro, tipografía grande (Inter Tight / Inter desde Google Fonts), tarjetas redondeadas.
  Si se cambia, actualizar el `?v=` del `<link>` en `index.html` para que no quede cacheado.
- `catalogo.json`: lista de cuchillos `[{"nombre","acero","mango","vaina","precio","fotos","descripcion"}]`;
  `fotos` son archivos dentro de `img/` (la primera va en la tarjeta, todas se ven en el visor al tocar la pieza;
  `foto` sola también sirve). Un precio «a definir» se muestra como «Precio a consultar».
- `galeria.json`: lista de fotos del taller (archivos de `img/`). El fondo del inicio hace fade por estas fotos
  **y** por todas las fotos de las piezas menos la portada: cada foto nueva que se suma entra sola al fade.
- Portadas (primera foto de cada pieza): **siempre** el recorte de macOS Vision sobre blanco (`foto_producto`, versión
  `-blanco.jpg`), con el cuchillo solo (si el recorte se lleva la mesa o la notebook, usar otra foto).
- Specs: el valor no repite la etiqueta (`"acero": "5160 — elástico de auto"`, no `"Acero 5160…"`); la página igual
  la saca si viene repetida.
- `img/`: fotos (nombres cortos, sin espacios). Antes de subirlas, achicarlas:
  `sips -Z 1600 -s formatOptions 82 img/foto.jpg --out img/foto.jpg` (los originales quedan en
  `~/discord-bot/data/adjuntos/cuchilleria-web/`).

Vista previa local: `python3 -m http.server 8080` dentro de la carpeta y abrir `http://localhost:8080`.
Publicación: GitHub Pages desde el repo `conradoColomer/tma_cuchillos`, rama `master` (raíz):
`https://conradocolomer.github.io/tma_cuchillos/`. Cada `git push` publica en un minuto.
