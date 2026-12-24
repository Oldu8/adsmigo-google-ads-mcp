# adsmigo: un conector MCP de Google Ads para Claude y ChatGPT

[English](README.md) · [Українська](README.uk.md) · **Español**

adsmigo es un asistente de IA para Google Ads en Claude y ChatGPT: lo pides en el chat, y el asistente lee la cuenta y prepara los cambios. Una persona aprueba cada cambio antes de que se aplique. Cada cambio aplicado va a un registro de cambios y su resultado se revisa a los 7, 14 y 30 días. El servicio está alojado: inicias sesión con Google y añades una dirección a tu asistente, sin proyecto de Google Cloud ni código.

**Sitio web:** [adsmigo.app/es/connector](https://adsmigo.app/es/connector)

## Qué hace

Describes la tarea con tus palabras. El asistente lee la cuenta, prepara los cambios y te los muestra antes de aplicar nada.

**Informes y auditorías**

- Cualquier informe de la cuenta: campañas, palabras clave, términos de búsqueda, productos, emplazamientos, conversiones
- Una auditoría enumera los problemas ordenados por dinero
- Un informe puede ir a una hoja de cálculo de Google en tu propio Drive

**Términos de búsqueda y palabras clave negativas**

- Encuentra los términos de búsqueda que gastan sin convertir
- Añade palabras clave negativas a una campaña o a nivel de cuenta
- Mantiene una lista compartida de negativas para varias campañas

**Palabras clave**

- Busca ideas de palabras clave con su volumen de búsqueda y pujas sugeridas
- Añade palabras clave con su tipo de concordancia
- Pausa o quita las que no funcionan
- Cambia las pujas una a una o en bloque

**Anuncios**

- Escribe anuncios adaptables de búsqueda y edita los que ya existen, sustituye una frase en todos los anuncios de una campaña y pausa los flojos
- Un lote grande va primero a una hoja de cálculo de Google como borradores, para que los edites

**Presupuestos y pujas**

- Mueve presupuesto entre campañas
- Cambia la estrategia de puja, el CPA objetivo y el ROAS objetivo
- Fija ajustes de puja por dispositivo, ubicación y programación de anuncios

**Recursos**

- Crea enlaces de sitio (sitelinks), textos destacados (callouts), fragmentos estructurados y recursos de llamada
- Los añade a la cuenta, a campañas o a grupos de anuncios en un solo cambio

**Segmentación y audiencias**

- Ubicaciones, idiomas y las horas en que se muestran tus anuncios
- Audiencias en campañas y grupos de anuncios, audiencias personalizadas y listas de remarketing
- Temas, sitios web y palabras clave de contenido en Display

**Exclusiones de emplazamientos**

- Encuentra las aplicaciones, los sitios y los canales de YouTube que malgastan dinero
- Los excluye de tus campañas con una sola lista de exclusiones

**Conversiones**

- Muestra qué acciones de conversión cuentan y por qué, crea una acción de conversión de sitio web o de llamadas y cambia sus ajustes
- La etiqueta en tu web la instalas tú

**Recomendaciones de Google**

- Enumera las recomendaciones que Google Ads da para la cuenta
- Aplica las que tú elijas

**Campañas nuevas**

- Monta una campaña de Búsqueda, Display, Performance Max o Generación de demanda a partir de tu descripción
- Configura presupuesto, segmentación, grupos de anuncios, palabras clave y anuncios

**Resultados de cambios anteriores**

- Revisa cada cambio aplicado a los 7, 14 y 30 días
- Lo compara con el resultado que debía dar
- Anota la conclusión en el registro de cambios

## Por tipo de campaña

- **Búsqueda** (crea y gestiona). Campañas, grupos de anuncios, palabras clave, anuncios adaptables de búsqueda, palabras clave negativas, pujas, presupuestos, programación de anuncios y recursos.
- **Performance Max** (crea y gestiona). Una campaña nueva con su primer grupo de recursos, también con un feed de Merchant Center y la elección de productos; grupos de recursos, recursos de texto, señales de audiencia y temas de búsqueda.
- **Display** (crea y gestiona). Campañas, anuncios adaptables de display con las imágenes que ya hay en tu cuenta, segmentación por temas, sitios web, palabras clave de contenido y audiencias, y exclusiones de emplazamientos.
- **Generación de demanda** (crea y gestiona). Campañas para YouTube, Discover y Gmail, anuncios de imagen y de vídeo en bloque, audiencias y segmentos similares.
- **Shopping** (solo campañas existentes). Informes de productos, campañas y términos de búsqueda; presupuestos, objetivos de puja, pausar y activar, palabras clave negativas. Una campaña de Shopping nueva se crea en Google Ads.
- **Vídeo** (solo campañas existentes). Informes, presupuestos, pausar y activar. Una campaña de Vídeo nueva se crea en Google Ads; para YouTube, el conector crea anuncios de vídeo de Generación de demanda.

Lo que no hace: no sube imágenes (los anuncios usan las imágenes que ya hay en tu cuenta) y no instala la etiqueta de Google en tu web.

## Cómo conectarlo

1. **Inicia sesión con Google.** Usa la cuenta de Google que tiene acceso a Google Ads, directamente o a través de una cuenta de administrador (MCC), y elige las cuentas publicitarias que quieres conectar.
2. **Copia la dirección de la cuenta.** Cada cuenta publicitaria tiene su propia dirección en el panel. Una conexión es una cuenta publicitaria, así que el asistente trabaja siempre en la cuenta que conectaste.
3. **Añádela a Claude o ChatGPT.** Añade la dirección como conector personalizado e inicia sesión una vez. Son unos cinco minutos.

Paso a paso, con qué comprobar y qué hacer si algo falla: [Cómo conectar Google Ads a Claude o ChatGPT](https://adsmigo.app/es/guides/connect-google-ads-to-claude-chatgpt).

## Cómo se protegen los cambios

El asistente nunca cambia la cuenta directamente: solo puede poner un cambio en la cola de aprobación. Cada cambio pasa por cuatro pasos.

- **Vista previa.** El asistente prepara el cambio, Google lo comprueba donde puede y tú ves exactamente qué va a cambiar: de qué a qué.
- **Aprobación de una persona.** El cambio se aplica solo cuando lo apruebas en tu asistente, tal como lo mostraba la vista previa.
- **Los cambios grandes se confirman en el panel.** Un presupuesto multiplicado por 3 o reducido a un tercio, una puja multiplicada por 3, un CPA o ROAS objetivo movido un 50 %: estos cambios esperan además la confirmación del propietario en el panel, aunque el asistente tenga permiso para aplicar cambios sin preguntar.
- **Un registro de cambios con revisiones.** Cada cambio aplicado se anota en una hoja de tu propio Google Drive, junto con el resultado que debería dar. A los 7, 14 y 30 días, el asistente lo revisa y anota si funcionó.

El plan gratuito es de solo lectura: no puede cambiar nada. Lo que guardamos está en [Qué datos guardamos y por qué](https://adsmigo.app/es/data).

## Lo que adsmigo no es

**No es el servidor MCP oficial de Google para Google Ads**

Google publica un servidor de código abierto pensado para desarrolladores: lo ejecutas tú, configuras un proyecto de Google Cloud y solo cambia recursos (assets), etiquetas y palabras clave negativas. adsmigo está alojado, solo necesita que inicies sesión con Google y además puede cambiar la cuenta, con la aprobación de una persona en cada cambio y un registro de cambios que se revisa.

**No es AdAmigo.ai ni adsmigo.com**

adsmigo no es AdAmigo.ai ni adsmigo.com: los nombres se parecen, pero adsmigo no tiene relación con ninguno de los dos. Su única dirección es adsmigo.app y trabaja solo con Google Ads.

Más sobre el servidor de Google: [Qué es un MCP de Google Ads y cómo funciona el servidor de Google](https://adsmigo.app/es/blog/what-is-google-ads-mcp). En qué se diferencia adsmigo de otros conectores que pueden cambiar una cuenta: [comparativa con siete de ellos](https://adsmigo.app/es/blog/google-ads-mcp-connectors-with-write-access).

## Precios

| | | |
|---|---|---|
| Gratis | 0 €  | Solo lectura: informes, auditorías, análisis; Una cuenta publicitaria; Límite diario de operaciones de Google Ads |
| Pro | 19 € al mes, IVA incluido (20 $) | Cambios a través de la cola de aprobación; Registro de cambios con revisiones a los 7, 14 y 30 días; Una cuenta publicitaria con cambios |
| Cada cuenta adicional | +5 € al mes (+5 $) | Otra cuenta publicitaria con cambios; La misma cola, el mismo registro y las mismas revisiones |

Cobro mensual. Cancela cuando quieras. Los precios en euros incluyen el IVA. Además, necesitas un plan de Claude o ChatGPT que admita conectores personalizados.

## Soporte

Este repositorio es la descripción pública del servicio. adsmigo es un servicio alojado: no hay nada que instalar y el código del servidor no está aquí.

[support@adsmigo.app](mailto:support@adsmigo.app) · [adsmigo](https://adsmigo.app/es)
