# Solvorn World — página web

Página pública de Solvorn World, publicada con GitHub Pages en <https://arxsolvorn.github.io/>.
Esta carpeta (`Web_Solvorn_World`) es el repositorio público `arxsolvorn.github.io` en GitHub.
Es HTML y CSS puro: no hay nada que compilar. Se edita aquí y se publica con un commit en GitHub Desktop.

| Dirección | Archivo | Qué es |
|---|---|---|
| `/` | `index.html` | Portada con la lista de apps |
| `/notas/` | `notas/index.html` | Ficha de Notas Solvorn |
| `/notas/privacidad/` | `notas/privacidad/index.html` | Política de privacidad (la enlaza Google Play) |
| `/apoyar/` | `apoyar/index.html` | «Donaciones»: QR de Yape (`img/yape-qr.jpg`), botón «Descargar QR» y cuatro cafés dibujados (S/ 1, 3, 5 y 12) |

Otros archivos: `css/estilo.css` (estilo común), `img/notas-solvorn.svg` (copia del logo de Notas, que lo genera
`herramientas/iconos.js` en ese proyecto), `.nojekyll` (para que GitHub publique los archivos tal cual).

## Reglas

- **Yape nunca se enlaza desde las apps ni desde Google Play.** La política de pagos de Google Play no deja mandar al usuario a
  pagar por fuera, ni siquiera donaciones. Por eso la política de privacidad no tiene menú ni enlace a «Apoyarnos».
- **Los botones de montos no abren Yape.** Yape no tiene enlace ni esquema público con monto fijo para cuentas personales
  (solo pasarelas o Yape Empresa, con comisión). Cada café dibujado (SVG en la misma página) se anima al tocarlo (cafecito: 1 humito;
  café grande: 3; café con pan: 3 y un cuchillito unta mantequilla; ultra capuchino: 3 y caen trocitos de chocolate) y copia
  un mensaje de agradecimiento distinto (`data-mensaje`) para pegarlo en el yapeo; el usuario escanea el QR y escribe el monto.
  Si cambias el CSS, sube el número de `estilo.css?v=` en esa página para que los navegadores no usen la copia vieja.
  El enlace «Descargar QR» usa el atributo `download` para guardar la imagen en el teléfono.
- **La política de Notas** es copia de `../Notas_Solvorn/recursos/politica-privacidad.md`: si cambia una, cambiar la otra y la fecha.
- **Nueva app:** crear su carpeta (`nombre/index.html` y `nombre/privacidad/index.html`) y agregar su tarjeta en `index.html`.
- **Dominio propio (más adelante):** comprarlo, ponerlo en GitHub → Settings → Pages → Custom domain y configurar el DNS como
  indica GitHub. Después cambiar la dirección de la política en Play Console.

Última revisión: 09-12-2026.
