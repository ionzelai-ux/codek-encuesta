# Encuesta de clientes · CODEK Training

Encuesta anónima para los clientes (https://encuesta.codektraining.es) y página privada de
resultados por entrenador. Las respuestas van al Apps Script del CRM (v18) y se guardan en
la hoja del CRM, pestañas **Encuesta** (gimnasio) y **Encuesta entrenadores** (una fila por
respuesta y entrenador).

- `index.html` — la encuesta. Arriba del `<script>` está `CFG`: la `RONDA` y la lista de
  entrenadores (se puede poner `foto: 'media/entrenadores/jesus.jpg'` a cada uno).
- `resultados.html` — los resultados, con la clave de la encuesta. Comparativa del equipo,
  ficha de cada entrenador (con botón para imprimirla sola) y la parte del gimnasio.
- Pruebas sin tocar la hoja: `?demo=1` en las dos páginas (`?demo=1&reset=1` empieza de cero).

## Puesta en marcha (una vez)

1. Apps Script del CRM: pega `crm/apps-script/Code.gs` (v18) y publica como **nueva versión**
   de la implementación de siempre (ver `crm/apps-script/README.md`).
2. En el editor de Apps Script, elige la función `configurarEncuesta` y pulsa **Ejecutar**.
   Crea las dos pestañas y escribe en el registro la **clave de resultados**. Guárdala.
3. Sube esta carpeta a un repo de GitHub, activa GitHub Pages (rama `main`, raíz) y añade en
   el DNS un CNAME `encuesta` → `ionzelai-ux.github.io`, igual que `semana`.

## Repetir la encuesta

Cambia `RONDA` en `index.html` (p. ej. `'2027-03'`). Quien ya la respondió podrá volver a
hacerlo y en resultados aparece un desplegable para elegir la ronda y comparar.
