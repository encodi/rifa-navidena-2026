# 🎄 Rifa Navideña 2026 | Un Pedacito de Belén

Ruleta para el sorteo en vivo de la rifa. Página: **https://rifa-pedacito-de-belen.pages.dev/**
Boletos y bases: https://navidadtejidaamano.rfs.mx/

## ¿Cómo se elige el número? (sin trampa)

Todo el código está en [`public/index.html`](public/index.html). Se puede revisar completo.

1. El número ganador se elige **antes** de que se vea la animación, con el generador aleatorio criptográfico del navegador:
   `crypto.getRandomValues` (función `randInt`). Usa *muestreo por rechazo*, así que los 80 números (00–79) tienen exactamente la misma probabilidad.
2. La ruleta solo se anima hasta caer en ese número. La cantidad de vueltas, la duración y el punto dentro de la casilla también son aleatorios.
3. La ruleta gira entre **todos** los boletos. Si cae un boleto **sin vender**, se avisa y **se repite el giro** automáticamente.
4. No hay ningún número, nombre ni resultado preestablecido en el código.

## Participantes

La lista de nombres y boletos se lee en vivo de una hoja pública de Google Sheets (`SHEET_CSV`).
Si no se puede leer, se usa la copia guardada en el código (`FALLBACK`).

## Publicar

Sitio estático en Cloudflare Pages:

```sh
npx wrangler@3 pages deploy public --project-name rifa-pedacito-de-belen --branch main
```
