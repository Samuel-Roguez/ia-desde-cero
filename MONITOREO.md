# Monitoreo del repositorio

> Este documento explica cómo se mantiene este repo al día. Todo es pasivo y
> con datos públicos: no se usan credenciales, no se escribe en repos ajenos
> y no se contacta con nadie.

## Qué se vigila

| Qué | Cómo | Cada cuánto |
|---|---|---|
| Enlaces externos vivos | Revisión manual semanal (el workflow de lychee está pendiente de activar, ver abajo) | Semanal |
| Enlaces internos entre archivos | Revisión manual semanal (misma comprobación) | Semanal |
| Precios y planes de las guías | Revisión manual: se abren las páginas oficiales de precios de Muse, ChatGPT, Dots y Grok | Semanal |
| Estrellas y licencias de los repos de skills | Revisión manual: se abren las páginas de GitHub de los 4 repos de [fuentes-fiables.md](fuentes-fiables.md) | Semanal |
| Versiones citadas (Hermes, Ollama, LM Studio) | Revisión manual: se comprueba la versión actual en la web oficial | Semanal |
| Disponibilidad por países (Muse, Dots) | Revisión manual: se comprueba si hay anuncios nuevos de lanzamiento | Semanal |

## Comprobación automática de enlaces (pendiente de activar)

El workflow `.github/workflows/comprobar-enlaces.yml` está preparado pero
**todavía no está activo en el repo**: falta añadirlo a la carpeta
`.github/workflows/`. Hasta que se active, la comprobación de enlaces se
hace a mano en la revisión semanal (ver la checklist de abajo).

Cuando se active, usará [lychee](https://github.com/lycheeverse/lychee)
(herramienta pública de código abierto) para comprobar todos los enlaces de
los archivos Markdown:

- **Cuándo correrá:** cada lunes a las 09:00 UTC y manualmente cuando se
  quiera (botón "Run workflow").
- **Qué hará:** pedirá cada enlace y marcará los que devuelvan error o no
  respondan. No modificará ningún archivo.
- **Secretos:** ninguno. El workflow no usará credenciales ni tokens.

## Qué pasa cuando algo falla

1. **La comprobación avisa:** la revisión semanal detecta el fallo (y,
   cuando el workflow esté activo, quedará registrado en la pestaña
   Actions del repo).
2. **Se marca como desactualizado:** se añade una nota `⚠️ Desactualizado
   desde <fecha>` en la sección afectada de la guía, para que nadie use un
   dato roto.
3. **Se abre una issue:** con la etiqueta `revisión`, describiendo qué enlace
   o dato falló y cuál es la fuente oficial para comprobarlo.
4. **Se corrige en la semana:** se actualiza el enlace o el dato con la
   fuente oficial y se actualiza la tabla de **Última revisión** del README.
5. **Si no se puede verificar:** el dato se marca como "por confirmar" en vez
   de inventar un sustituto.

## Revisión manual semanal (checklist)

- [ ] Abrir muse.ai y la página de suscripciones: ¿cambió algún precio o país?
- [ ] Abrir chatgpt.com/pricing: ¿cambió algún plan?
- [ ] Abrir grok.com/pricing: ¿cambió algún plan?
- [ ] Abrir openai.com/index/introducing-dots: ¿cambió el acceso a Dots?
- [ ] Abrir los 4 repos de skills: ¿cambiaron estrellas, licencia o último commit?
- [ ] Abrir hermesagent.com, ollama.com y lmstudio.ai: ¿hay
      versión nueva que cambie la guía?
- [ ] Actualizar la tabla de **Última revisión** del README con la fecha y
      lo revisado.

## Qué NO hace este monitoreo

- No accede a cuentas ni usa credenciales de ningún tipo.
- No escribe en repositorios ajenos ni abre issues fuera de este repo.
- No contacta con Meta, OpenAI, xAI ni ninguna empresa.
- No aprueba ni fusiona cambios automáticamente: todo cambio lo revisa una
  persona.

## Última revisión del monitoreo

| Fecha | Qué se revisó |
|---|---|
| 9 de diciembre de 2026 | Primera versión del documento. El workflow de lychee quedó preparado pero pendiente de añadir al repo. |
| 10 de diciembre de 2026 | Auditoría factual completa del repo: enlaces comprobados, precios y planes verificados contra las fuentes oficiales y correcciones aplicadas en las guías. El workflow de lychee sigue pendiente de activar. |
