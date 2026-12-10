# Fuentes fiables de skills y repos

> Última revisión: 10 de diciembre de 2026. Estrellas y licencias comprobadas
> en GitHub en esa fecha. Las estrellas miden popularidad, no seguridad: lee
> siempre antes de instalar.

## Qué es una skill

Una skill es una carpeta con un archivo `SKILL.md` (instrucciones) y, a veces,
scripts y documentos de referencia. Tu asistente la carga cuando la tarea lo
pide. Las skills amplían lo que el asistente sabe hacer, pero también amplían
lo que puede tocar: una skill puede incluir scripts que el agente ejecutará.
Por eso la regla es: **lee antes de instalar, instala solo lo que necesitas**.

El formato es un estándar abierto ([agentskills.io](https://agentskills.io)):
Anthropic lo publicó en diciembre de 2025 y en octubre de 2026 lo donó a la
Agentic AI Foundation (Linux Foundation). Más de 70 plataformas lo usan.

## Cómo decidir si un repo es fiable

Antes de instalar nada, comprueba estos 5 puntos:

1. **Autoría clara:** ¿quién lo mantiene? ¿Una empresa conocida o un autor
   con historial? Si no hay autor visible, no lo instales.
2. **Licencia:** el repo debe mostrar su licencia (MIT, Apache 2.0...). Sin
   licencia, no sabes qué puedes hacer con ese código.
3. **Mantenimiento:** último commit reciente, issues respondidas, sin
   archivados. Un repo parado un año es un repo que nadie vigila.
4. **Contenido legible:** abre el `SKILL.md` y los scripts. Si no entiendes
   qué hace, no lo instales.
5. **Instala solo lo que necesitas:** cada skill instalada carga su
   descripción en el contexto del agente. Instalar 200 skills "por si acaso"
   empeora el trabajo, no lo mejora.

## Repositorios recomendados

### 1. anthropics/skills — el oficial de Anthropic

- **Enlace:** [github.com/anthropics/skills](https://github.com/anthropics/skills)
- **Qué es:** el repositorio público de skills de referencia de Anthropic,
  la empresa que creó el formato.
- **Por qué es fiable:** es la fuente que la propia documentación de Anthropic
  nombra como origen de confianza. 206.659 estrellas (10 de diciembre de 2026),
  mantenido por Anthropic, con commits recientes.
- **Qué trae:** 19 skills, entre ellas `skill-creator` (para escribir tus
  propias skills), `mcp-builder`, `webapp-testing`, `frontend-design` y las
  cuatro skills de documentos (`docx`, `pdf`, `pptx`, `xlsx`).
- **Licencia:** por skill; muchas son Apache 2.0. Comprueba la licencia en la
  carpeta de cada skill.
- **Aviso:** el propio README dice que son ejemplos con fines demostrativos y
  educativos. Pruébalas antes de usarlas para algo crítico.
- **Instalación:** `/plugin marketplace add anthropics/skills` y luego
  `/plugin install document-skills@anthropic-agent-skills` o
  `/plugin install example-skills@anthropic-agent-skills`.

### 2. obra/superpowers — metodología completa de desarrollo

- **Enlace:** [github.com/obra/superpowers](https://github.com/obra/superpowers)
- **Qué es:** un marco de trabajo completo para que tu agente de código
  trabaje como un equipo: primero pregunta y diseña, luego planifica, luego
  ejecuta con subagentes y revisa.
- **Por qué es fiable:** 335.891 estrellas y 29.997 forks (verificado en
  GitHub el 10 de diciembre de 2026), licencia MIT, más de 680 commits,
  17 releases,
  mantenido activamente desde octubre de 2025. Está en los marketplaces
  oficiales de Claude Code, Codex, Cursor, Gemini y otros.
- **Qué trae:** skills de brainstorming, planificación, desarrollo dirigido
  por subagentes, TDD (red-green-refactor), revisión de código y cierre de
  ramas. Es una metodología, no una colección suelta.
- **Para quién es:** para quien programa con un agente de código y quiere un
  método serio, no para uso general.
- **Instalación:** en Claude Code,
  `/plugin install superpowers@claude-plugins-official`. Sigue su README para
  otros asistentes.

### 3. wshobson/agents — catálogo enorme de plugins y skills

- **Enlace:** [github.com/wshobson/agents](https://github.com/wshobson/agents)
- **Qué es:** un catálogo de 93 plugins con 199 agentes, 185 skills y 103
  comandos para Claude Code, Codex, Cursor, OpenCode, Antigravity, GitHub
  Copilot y Pi.
- **Por qué es fiable:** 43.418 estrellas (10 de diciembre de 2026), licencia MIT, mantenimiento
  activo (últimos commits en diciembre de 2026), 88 contribuidores.
- **Qué trae:** de todo: Python, JavaScript, revisión de código, tests,
  infraestructura, seguridad. Es un catálogo, no un método: instala solo el
  plugin que necesites.
- **Aviso:** no publica versiones etiquetadas: instalar es tomar lo que haya
  en la rama principal ese día. Revisa el contenido antes de instalar.
- **Instalación:** `/plugin marketplace add wshobson/agents`.

### 4. ComposioHQ/awesome-claude-skills — colección instalable

- **Enlace:** [github.com/ComposioHQ/awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills)
- **Qué es:** una colección instalable con 864 archivos `SKILL.md` más
  enlaces a más skills.
- **Por qué es fiable:** 81.379 estrellas y 10.211 forks (datos de la API de
  GitHub a 10 de diciembre de 2026), licencia Apache-2.0 declarada en su
  README (no hay archivo LICENSE en la raíz del repo; cada skill puede
  tener su propia licencia: compruébala en su carpeta).
- **Qué trae:** skills de todo tipo, organizadas por categoría, listas para
  instalar.
- **Aviso:** con 864 skills, la tentación es instalar demasiadas. Elige 3–5
  como mucho y solo las que vayas a usar.
- **Instalación:** sigue su README (instalación por skill).

## Aviso de seguridad (léelo antes de instalar nada)

- **Las estrellas no son una auditoría.** Un repo puede ser popular y tener
  un script peligroso. Lee el `SKILL.md` y los scripts antes de instalar.
- **Una skill puede ejecutar código.** Si un script descarga cosas de
  internet, escribe en tu disco o envía datos fuera, tienes que saberlo antes,
  no después.
- **No instales skills a ciegas** desde hilos de redes sociales o vídeos.
  Instala solo desde los repos de esta lista o desde marketplaces oficiales.
- **Sin licencia, sin instalación.** Si un repo no muestra licencia, no lo
  uses en nada serio.
- **Si algo huele mal, no lo instales.** Un README vacío, sin autor, sin
  commits recientes o con promesas exageradas es motivo suficiente para pasar.

## Qué NO está en esta lista (y por qué)

- **Listas "awesome" pequeñas o sin mantener:** hay decenas de listas de
  skills en GitHub con pocas estrellas, sin commits recientes o sin autor
  claro. No pasan el filtro de fiabilidad.
- **Blogs oscuros y guías sin autor:** muchos artículos recomiendan skills
  sin haberlas leído. Si la fuente no dice quién escribe ni cuándo se
  verificó, no entra en este repo.
- **Nuestras adaptaciones locales:** este repo solo referencia los repos
  públicos originales. No se incluyen copias ni adaptaciones propias.

---

*Por [Samuel Roguez](https://samuelroguez.com) — marketing digital,
automatizaciones y SEO local en Tenerife. ¿Te ayudo con tu negocio? Pide tu
diagnóstico gratuito.*
