# Agentes locales — guía rápida para empezar

> Última revisión: 10 de diciembre de 2026. Precios y requisitos verificados
> en las webs oficiales. Verifica la versión actual antes de instalar.

## Qué es un agente local

Un agente local es un asistente de IA que **corre en tu propio ordenador**
(o en un servidor que tú controlas) en lugar de vivir en la nube de una
empresa. Tú instalas el programa, tú eliges el modelo y tus datos no salen
de tu máquina salvo que tú decidas conectar un servicio en la nube.

No es lo mismo que un asistente en la nube (Muse, ChatGPT, Grok): es otra
forma de trabajar, con otras ventajas y otros costes.

## Cuándo compensa frente a la nube

| | Asistente en la nube | Agente local |
|---|---|---|
| Privacidad | Tus datos van a los servidores del proveedor | Los datos se quedan en tu máquina |
| Control | La empresa decide el modelo, los límites y los precios | Tú eliges el modelo y la configuración |
| Coste | Suscripción mensual | Gratis el software; pagas el hardware y, si usas un modelo de pago, su API |
| Instalación | Abrir una web o instalar una app | Instalar, configurar y mantener tú mismo |
| Potencia | Modelos frontera, siempre actualizados | Limitado por tu RAM y tu GPU |
| Disponibilidad | Depende del país y del proveedor | Funciona donde funcione tu ordenador |

**Compensa si:** trabajas con datos sensibles o de clientes, quieres control
total del entorno, no quieres depender de suscripciones ni de la disponibilidad
por países, o te gusta trastear.

**No compensa si:** quieres empezar ya sin instalar nada, necesitas el modelo
más potente del mercado o tu ordenador es modesto. En ese caso, empieza por
una guía en la nube y vuelve aquí cuando lo necesites.

## Hermes Agent — el agente local principal

### Qué es

**Hermes Agent** es un agente de IA de código abierto (licencia MIT) creado
por **Nous Research**. Es un agente con un bucle de aprendizaje incorporado:
crea skills a partir de su experiencia, las mejora mientras trabaja, busca en
sus propias conversaciones pasadas y construye un modelo de quién eres con el
tiempo. Corre en tu portátil, en un VPS barato, en un clúster con GPU o en
infraestructura serverless. Puedes hablar con él desde Telegram mientras
trabaja en una máquina en la nube.

### Instalación

Hay dos formas oficiales:

**Opción A — Hermes Desktop (lo fácil):** descarga el paquete desde la web
oficial de Hermes. macOS 13 o superior (solo Apple Silicon), Windows 11
22H2 o superior y Linux (AppImage para Ubuntu 22.04 / Debian 12 o
superior). El paquete instala la app de escritorio y la línea de comandos
juntas.

**Opción B — Instalador de una línea (solo terminal, Linux, macOS y WSL2):**

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

Para Windows sin escritorio, la documentación oficial incluye un instalador
de PowerShell: síguelo desde la
[documentación oficial](https://hermesagent.com/docs) y léelo
antes de ejecutarlo.

El instalador prepara su propio runtime (Python 3.14, Node.js, ripgrep,
FFmpeg) y crea el comando `hermes`. Después ejecuta `hermes setup` para el
asistente de configuración. También hay imagen de Docker y paquete para
Android/Termux (el de Termux aún no es fiable: ver «Estado verificado» más
abajo).

> ⚠️ Lee el script de instalación antes de ejecutarlo. Es un consejo general
> para cualquier instalador de una línea, no solo para este.

### Modelos: qué necesita para pensar

Hermes es el agente, no el modelo. Para pensar necesita conectarse a un
modelo, y tú eliges cuál: Nous Portal, una suscripción, una clave de API o
un modelo local (por ejemplo, con Ollama o LM Studio, ver abajo).

### Qué puede hacer

- Ejecutar tareas con terminales en local, Docker, SSH, Modal, Daytona,
  Vercel Sandbox y más.
- Crear y mejorar sus propias skills a partir de la experiencia.
- Recordar conversaciones pasadas y aprender tus preferencias.
- Trabajar en segundo plano y avisarte por Telegram.

### Ventajas

- Código abierto (MIT): puedes leer cada línea.
- Tus datos están en tu infraestructura, no en la nube de un proveedor.
- Eliges el modelo: local, de pago o el que quieras.
- Funciona en casi cualquier sitio: portátil, VPS, Docker, servidor.

### Limitaciones reales

- **Instalación más compleja** que una app de la nube: terminal, dependencias
  y configuración. No es "descargar y listo".
- **Tú eres el soporte:** si algo falla, lo arreglas tú con la documentación
  y la comunidad.
- **El modelo local depende de tu hardware:** un modelo pequeño en un portátil
  no rinde como un modelo frontera en la nube.
- **La documentación cambia rápido:** es un proyecto joven y en desarrollo
  activo.

### Estado verificado el 9 de diciembre de 2026

- **Paquete de Termux (Android): sigue sin funcionar de forma fiable.** A
  9 de diciembre de 2026, la guía oficial de Termux de Nous Research
  mantiene el aviso de que el paquete está roto, que la corrección está en
  curso y que aún no se ha publicado ninguna versión estable para Termux
  (solo existe el canal canary, de prelanzamiento, para dispositivos
  Android aarch64). Si quieres probarlo en el móvil, sigue la guía oficial
  APT de Termux y asume que puede fallar; para un uso estable, instala
  Hermes en un ordenador o servidor.
- **Requisitos exactos de hardware para modelos locales:** Hermes no publica
  una tabla propia; el requisito lo marca el modelo que conectes (ver la
  regla de Ollama más abajo).

## Ollama — el motor para correr modelos en local

Ollama no es un agente: es la herramienta más usada para **descargar y correr
modelos de lenguaje en tu propio ordenador**. Es lo que conecta Hermes (o
cualquier agente local) con un modelo que vive en tu máquina.

- **Descarga:** [ollama.com](https://ollama.com) (macOS, Windows, Linux y
  Docker). En Linux: `curl -fsSL https://ollama.com/install.sh | sh`.
- **Precio:** gratis y de código abierto (MIT). Sin cuenta. Hay un plan Pro
  opcional (20 $/mes) solo para derivar trabajo a la nube cuando tu hardware
  no da más.
- **Primer modelo:** `ollama pull llama3.2` y luego `ollama run llama3.2`.
  La biblioteca de modelos está en [ollama.com/library](https://ollama.com/library).
- **Hardware (regla orientativa):** ~1 GB de memoria por cada 1.000 millones
  de parámetros. 8 GB de RAM mínimo; 16 GB recomendados. Un modelo de 7B
  necesita unos 8 GB; uno de 13B, unos 16 GB; uno de 70B, unos 48 GB.
- **Servidor local:** Ollama expone una API en `http://localhost:11434`.

## LM Studio — la app de escritorio para modelos locales

LM Studio es una **aplicación de escritorio gratuita** (de Element Labs) para
buscar, descargar y correr modelos abiertos en tu ordenador, con interfaz
gráfica y sin tocar la terminal.

- **Descarga:** [lmstudio.ai/download](https://lmstudio.ai/download).
- **Requisitos:** macOS 14 o superior con Apple Silicon (los Intel no son
  compatibles), Windows x64 con AVX2 o ARM64, Linux (Ubuntu 20.04 o superior).
  16 GB de RAM recomendados; con 8 GB solo modelos pequeños.
- **Cómo se usa:** abre la pestaña Discover, busca un modelo (por ejemplo,
  `qwen3`), descárgalo y cárgalo. Puedes chatear en la app o arrancar su
  servidor local en `http://localhost:1234`.
- **Motores:** llama.cpp (formato GGUF) en todas las plataformas y MLX en
  Apple Silicon.
- **Licencia:** la app no es de código abierto (su código no se publica),
  aunque su herramienta de línea de comandos y sus SDK sí son MIT. Se permite
  uso personal y empresarial interno.

## Cómo se combinan

El esquema típico es: **Hermes Agent + Ollama (o LM Studio)**. Hermes es el
agente que planifica y actúa; Ollama o LM Studio le ponen el modelo local
para pensar. Si un día quieres más potencia, cambias el modelo por una clave
de API en la nube sin cambiar de agente.

## 5 errores típicos de principiante

### 1. Instalar un modelo más grande que tu RAM
El error más común. Un modelo de 70B en un portátil con 8 GB no arranca o va
a paso de tortuga.
**Solución:** aplica la regla de 1 GB por cada 1.000 millones de parámetros y
empieza por un modelo pequeño (1B–4B). Sube de tamaño solo si te sobra memoria.

### 2. Pensar que "local" significa "sin internet para nada"
Los modelos corren en tu máquina, pero descargarlos, actualizar el programa
o conectar servicios (correo, calendario) sigue necesitando internet.
**Solución:** local significa que tus datos no salen, no que vivas
desconectado. Planifica las descargas con buena conexión.

### 3. Ejecutar instaladores de una línea sin leerlos
Un `curl ... | bash` ejecuta código en tu ordenador. La mayoría son
legítimos, pero debes saber qué vas a ejecutar.
**Solución:** descarga el script, léelo por encima y ejecútalo después. Si no
entiendes nada de lo que hace, busca la opción con instalador gráfico.

### 4. Exponer el servidor local a internet
Ollama (puerto 11434) y LM Studio (puerto 1234) escuchan en tu máquina sin
autenticación por defecto. Si los abres a la red, cualquiera puede usarlos.
**Solución:** déjalos en `localhost` (solo tu máquina) y no abras esos puertos
en el router ni uses túneles sin saber lo que haces.

### 5. Esperar calidad de modelo frontera en un portátil
Un modelo de 7B en local no escribe, razona ni programa como el modelo más
grande de la nube. Es útil, pero no es lo mismo.
**Solución:** usa lo local para lo privado y lo cotidiano, y la nube para lo
que exige máxima calidad. No es una competición: se combinan.

## Fuentes oficiales

- Hermes Agent: [hermesagent.com](https://hermesagent.com)
- Documentación de Hermes: [hermesagent.com/docs](https://hermesagent.com/docs)
- Código de Hermes: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)
- Ollama: [ollama.com](https://ollama.com) y biblioteca de modelos
  [ollama.com/library](https://ollama.com/library)
- LM Studio: [lmstudio.ai](https://lmstudio.ai) y descargas
  [lmstudio.ai/download](https://lmstudio.ai/download)

---

*Por [Samuel Roguez](https://samuelroguez.com) — marketing digital,
automatizaciones y SEO local en Tenerife. ¿Te ayudo con tu negocio? Pide tu
diagnóstico gratuito.*
