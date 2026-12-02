# guitarra-jota

Tracker personal de práctica de guitarra. Un solo archivo (`index.html`), sin dependencias, que guarda el progreso en el navegador (`localStorage`) y permite exportarlo/importarlo como JSON.

**App publicada:** https://jjgarcia-cpu.github.io/guitarra-jota/

## Qué incluye

- **Hoy:** elegís 5 / 15 / 30 / 60 minutos y te muestra la rutina y el foco técnico del día. Registrás la sesión en un toque.
- **Racha:** días seguidos, récord, total de sesiones y los últimos 14 días en una tira visual.
- **Repertorio:** las 4 canciones del mes con progresión, patrón de arpegio y estado (`no empezada` / `en progreso` / `fluida`).
- **Banco:** la tabla de rutinas por duración.
- **Chequeo:** registro mensual de la grabación de referencia.
- **Guía:** instrucciones y respaldo dentro de la app.

## Cómo usarla (guía rápida)

1. **Abrí la URL** desde la compu o el celu. Podés agregarla a la pantalla de inicio.
2. **Elegí el tiempo** que tenés hoy en la pestaña *Hoy*.
3. **Tocá** siguiendo la rutina sugerida.
4. **Registrá la sesión** con el botón. Eso suma la racha y guarda canción y nota.
5. **Revisá la racha** en la pestaña *Racha*. Si aparece en rojo, tocá 5 minutos y volvés.
6. **Actualizá el repertorio** cuando una canción avance.
7. **Una vez por mes**, grabate y anotá en *Chequeo* qué cambió.

## Regla de consistencia

**Nunca dos días seguidos sin tocar.** El día flojo es una sesión de 5 minutos y cuenta igual. La racha no se mide en horas, se mide en no cortar.

## Respaldo y cambio de dispositivo

El progreso vive en el navegador donde lo usás. Para respaldarlo o pasarlo a otro dispositivo:

1. Pestaña *Guía* → **Exportar progreso**. Se descarga `progreso-guitarra-AAAA-MM-DD.json`.
2. En el otro dispositivo, *Guía* → **Importar progreso** y elegís ese archivo.

Si limpiás los datos del navegador, reimportá el último JSON. El archivo `progreso.json` del repo es un estado inicial de referencia, no se actualiza solo.

## Notas

- Las progresiones del repertorio son **simplificaciones para practicar el patrón**. La versión real sale de la búsqueda indicada en cada ficha (no se incluyen letras ni transcripciones completas).
- Dedos: `p` = pulgar, `i` = índice, `m` = medio, `a` = anular.
- Criolla + uñas: atacá con yema y uña, sin tensión.

## Desarrollo

No hay build. Editás `index.html` y listo. Para probar local:

```bash
python3 -m http.server 8000
# abrir http://localhost:8000
```

> Abrir el archivo con `file://` también funciona, pero algunos navegadores restringen `localStorage` en ese origen. Para uso diario, usá la URL de GitHub Pages.
