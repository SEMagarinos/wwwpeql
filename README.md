# wwwpeql

Sitio estático de https://www.putoelquelee.com.ar, publicado con GitHub Pages. Todo está en `index.html`, sin librerías.

- Al entrar salen papelitos de colores desde las esquinas de abajo y cae una lluvia desde arriba.
- "Puto el que lee" aparece palabra por palabra, cada una con rebote, en su color y con su propia explosión de papelitos. Después se quedan meciéndose.
- Tocar o hacer clic en cualquier parte tira más papelitos (con el teclado: espacio o Enter).
- Favicon: las iniciales P E Q L en los colores de cada palabra (`favicon.ico`, `icon-192.png`, `apple-touch-icon.png` para iPhone).
- Si el sistema tiene activado "reducir movimiento", se ve una versión suave: las palabras aparecen sin rebotar y cae una lluvia liviana. Agregando `?fiesta` a la dirección se fuerza la versión completa.

## Marca

En `marca/`:

- `logo.svg` / `logo.png`: "Puto el que lee" apilado, cada palabra en su color, sobre fondo violeta con papelitos (1000×1000).
- `logo-transparente.svg` / `logo-transparente.png`: el mismo, sin fondo.
- `bimi.svg`: las iniciales P E Q L para BIMI (el logo que muestran algunos clientes de correo junto al remitente). Es SVG Tiny PS, cuadrado, con fondo sólido y las letras como trazos.

`og.png` (1200×630) es la vista previa al compartir el enlace.

Los SVG se generan con la tipografía Bagel Fat One convertida a trazos, así que no dependen de que la tipografía esté instalada.

## BIMI

**Activo desde el 02/12/2026:** los dos registros de abajo están cargados en Cloudflare (cuenta Magarinos Sites).

El archivo `marca/bimi.svg` se publica en https://www.putoelquelee.com.ar/marca/bimi.svg. Para que se use hacen falta dos registros DNS:

| Nombre | Tipo | Valor |
|---|---|---|
| `_dmarc` | TXT | `v=DMARC1; p=reject; adkim=s; aspf=s` |
| `default._bimi` | TXT | `v=BIMI1; l=https://www.putoelquelee.com.ar/marca/bimi.svg;` |

BIMI solo aparece en los mails que **salen** de `@putoelquelee.com.ar`. Hoy el dominio solo recibe correo con Cloudflare Email Routing: `lee@` y `leido@` se reenvían a una casilla de Gmail, y el resto de las direcciones se descarta. Si algún día se envía correo desde el dominio, el servicio de envío tiene que estar en el SPF y firmar con DKIM del dominio, y recién ahí conviene revisar el DMARC. Gmail y Apple Mail además exigen un certificado de marca (VMC o CMC); Yahoo y otros lo muestran sin certificado.
