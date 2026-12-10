# Errores comunes al empezar con un asistente de IA

> Última revisión: 10 de diciembre de 2026.

Estos 8 fallos se repiten en todos los asistentes (Muse, ChatGPT, Dots, Grok).
Si solo lees un archivo de este repo, que sea este.

## 1. Dar permisos sin leer

**El fallo:** conectar el correo, el calendario, las fotos y los archivos en
el primer inicio, aceptando todo sin mirar.

**Por qué es un problema:** cada permiso es una puerta que abres. Un asistente
con acceso a todo puede leer, mover o compartir más de lo que esperabas, y
luego es difícil saber qué tocó.

**La solución:** conecta solo lo imprescindible para tu primera tarea. Prueba
una semana. Añade permisos solo cuando te hagan falta, uno a uno. Revisa los
permisos conectados una vez al mes.

## 2. Conectar cuentas sin revisar qué datos ve

**El fallo:** dar acceso a Gmail o a Drive sin comprobar qué puede leer el
asistente.

**Por qué es un problema:** algunos asistentes leen todo el historial para
"aprender tus preferencias". Eso incluye correos viejos, facturas y datos de
terceros.

**La solución:** antes de conectar una cuenta, lee qué datos pide y para qué.
Si puedes, limita el acceso (una carpeta, una etiqueta) en lugar de dar acceso
total.

## 3. Esperar que haga cosas que no puede

**El fallo:** pedirle que garantice un resultado ("consígueme este precio",
"asegúrate de que esto es verdad") o que haga algo fuera de sus permisos
(saltar un inicio de sesión, completar un pago sin aprobación).

**Por qué es un problema:** el asistente intentará hacerlo igualmente y te
dará una respuesta que parece correcta. O pedirá tu aprobación para algo que
no debería hacer.

**La solución:** aprende qué puede y qué no puede hacer tu asistente (cada
guía de este repo tiene su apartado). Si te pide aprobar algo delicado, lee
qué va a hacer antes de aceptar.

## 4. Pagar el plan equivocado el primer día

**El fallo:** suscribirse al plan de pago antes de probar el gratis, o pagar
por una función que está en otro plan (el modo agente completo de ChatGPT
no está en Go —solo acceso limitado en escritorio—; Grok Bot no está en el
plan gratis de Grok).

**Por qué es un problema:** pagas por algo que no necesitabas o que no
incluye lo que querías. Y cambiar de plan a veces es permanente.

**La solución:** usa el plan gratis una o dos semanas. Anota qué te falta
(límites, funciones) y elige el plan que cubra exactamente eso. Compara el
precio en la web y en la tienda de apps: a veces cambia.

## 5. Instalar desde sitios no oficiales

**El fallo:** descargar la app desde un enlace de un vídeo, un anuncio o una
web de descargas.

**Por qué es un problema:** hay copias falsas de ChatGPT, Grok y otros
asistentes que cobran por lo gratis o, peor, roban tus datos. Es el timo más
común con diferencia.

**La solución:** descarga solo desde la web oficial del producto o desde la
App Store / Google Play / Microsoft Store, comprobando que el editor sea la
empresa real (OpenAI, xAI, Meta Platforms). Si el editor no coincide, no la
instales.

## 6. Subir datos sensibles sin pensar

**El fallo:** pegar contraseñas, DNI, números de tarjeta, datos de clientes o
documentos internos en el chat.

**Por qué es un problema:** esos datos viajan a los servidores del proveedor
y pueden usarse para entrenar modelos o quedar en el historial. Con datos de
clientes, además, puedes estar incumpliendo la ley.

**La solución:** no subas nada sensible el primer día. Lee la política de
datos del asistente. Usa los chats temporales o el modo sin historial para lo
delicado. Y nunca pegues una contraseña en un chat.

## 7. No revisar el trabajo

**El fallo:** copiar y pegar la respuesta tal cual, o dejar que el agente
trabaje horas sin mirar lo que hace.

**Por qué es un problema:** los asistentes se equivocan con total seguridad
aparente: inventan cifras, fechas y citas. Un error sin revisar en un
documento de trabajo o en una reserva es un problema real.

**La solución:** verifica cifras, fechas y afirmaciones importantes en la
fuente original. Pide al asistente que te enseñe qué hizo y revísalo antes
de darlo por bueno. La regla es simple: **si importa, se comprueba**.

## 8. Creer que el enlace de GitHub da posicionamiento SEO

**El fallo:** pensar que poner un enlace en un README de GitHub mejora el
posicionamiento de tu web.

**Por qué es un problema:** los enlaces de GitHub son **nofollow**: no
transmiten autoridad directa para posicionar. Quien te venda un enlace de
GitHub como truco SEO te está vendiendo humo.

**La solución:** usa los enlaces de GitHub para lo que sí valen: tráfico de
referencia y visibilidad de marca. Si alguien llega a tu web desde un repo
útil, eso es un visitante real, y eso sí vale.

## Checklist del primer día

- [ ] Instalé el asistente solo desde la web o tienda oficial.
- [ ] Estoy en el plan gratis y sé cuál es su límite.
- [ ] Conecté solo una cuenta (o ninguna).
- [ ] No he subido contraseñas ni datos sensibles.
- [ ] He probado una tarea pequeña y revisado el resultado.
- [ ] Sé dónde se cancelan la suscripción y los permisos.

## Ya la he liado: ¿qué hago?

- **Pagué el plan equivocado:** cancela la suscripción en la misma plataforma
  donde la compraste (tienda o web). La mayoría no devuelve el mes en curso,
  pero no se renueva.
- **Conecté demasiadas cuentas:** ve a los ajustes de conexiones y desconecta
  las que no uses. Cambia la contraseña de las cuentas sensibles si el
  asistente tuvo acceso a ellas.
- **Subí datos sensibles:** borra la conversación si el asistente lo permite
  y cambia las credenciales afectadas. No lo dejes para mañana.
- **Instalé una app falsa:** desinstálala, cambia las contraseñas que
  introdujiste en ella y revisa los cargos de tu cuenta.
- **El asistente hizo algo que no debía:** revisa el historial, deshaz el
  cambio si puedes y reduce sus permisos antes de seguir usándolo.

---

*Por [Samuel Roguez](https://samuelroguez.com) — marketing digital,
automatizaciones y SEO local en Tenerife. ¿Te ayudo con tu negocio? Pide tu
diagnóstico gratuito.*
