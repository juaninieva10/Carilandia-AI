# Carilandia AI - Proyecto final de AI Automation

## 1. Caso de negocio y ROI
Elegí Carilandia Eventos Infantiles porque es un emprendimiento familiar que recibe consultas sobre talleres y animaciones. Mi objetivo fue automatizar las preguntas repetidas y reunir los datos necesarios para preparar presupuestos. Los precios, las reservas y la disponibilidad los sigue confirmando una persona.

Para calcular el ROI tomé un ejemplo estimado, no datos reales de facturación:

- 100 consultas por mes.
- 6 minutos de atención manual y 2 minutos de revisión con el bot por consulta.
- Ahorro de 400 minutos al mes (6 horas y 40 minutos).
- Valor estimado de la hora: $6.000 ARS. Ahorro mensual: $40.000.
- Inversión inicial: 10 horas de trabajo ($60.000). Costo mensual estimado de electricidad y mantenimiento: $10.000.

El ahorro neto sería de $30.000 por mes. Recuperaría la inversión en 2 meses. En un año, tomando todos los costos, el ROI sería (480.000 - 180.000) / 180.000 x 100 = 166,7%. Con 25 consultas al mes cubriría el costo mensual, sin contar la inversión inicial. Estos números son supuestos que tendría que comprobar con el uso real.

## 2. Cómo funciona
El Schedule Trigger inicia el workflow cada 3 minutos. Google Sheets guarda el ID del último mensaje procesado. HTTP Request consulta la API de Telegram y trae un mensaje por vez, usando el último ID más uno. Split Out separa el resultado. IF comprueba que sea un mensaje de texto y que no sea un comando. Edit Fields prepara los datos para el agente. El agente responde por Telegram y después se actualiza el ID en Sheets. Si el mensaje no cumple la condición, se actualiza el ID sin responder.

Las dos fuentes de entrada son Telegram y Google Sheets. Además, el agente consulta Supabase para buscar información sobre Carilandia.

## 3. Por qué elegí un agente y un modelo local
Elegí AI Agent porque no todas las consultas necesitan la misma respuesta. Puede buscar información, pedir datos que faltan o indicar que el equipo debe confirmar una propuesta. Una cadena simple de LLM no me daba la misma flexibilidad para usar herramientas y memoria. Por ahora no hay un aviso automático al equipo comercial.

Usé Ollama con llama3.2:3b porque puedo ejecutarlo en mi computadora sin pagar por cada consulta al modelo. También tengo que considerar el consumo eléctrico, el equipo y el mantenimiento. Una alternativa sería usar una API de un modelo en la nube, que podría responder más rápido pero tendría un costo por uso. No hice una comparación de precios real. Si las respuestas tardan más de un minuto habitualmente o se acumulan más de cinco mensajes, evaluaría esa alternativa. Telegram, Sheets y Supabase necesitan internet, aunque el modelo sea local.

## 4. RAG y memoria
Armé un workflow separado para cargar la información. En Edit Fields guardé un texto corto con los servicios de Carilandia. Default Data Loader toma ese texto y Embeddings Ollama lo convierte en vectores con nomic-embed-text:latest (768 dimensiones). Supabase los guarda en carilandia_documents. El agente busca información con match_carilandia_documents.

Elegí RAG para poder ampliar o actualizar el catálogo sin tener que cambiar todo el prompt. En esta primera versión el texto es corto y usé la configuración de división de texto del nodo sin personalizarla. No medí la cantidad de fragmentos ni comparé tamaños y solapamientos. Es una mejora pendiente.

Simple Memory usa el ID del chat para recordar los datos de la conversación. Probé la continuidad de una conversación, pero me falta probar dos chats distintos y comprobar qué sucede al reiniciar n8n.

## 5. Manejo de errores
- Si no hay mensajes pendientes, Split Out no entrega datos al agente.
- Si llega un comando o un mensaje sin texto, IF lo envía por la rama false y actualiza el ID para no volver a procesarlo.
- Si falta información, el prompt indica que el agente debe pedir los datos necesarios. Si no puede verificar información, debe aclararlo. Por ejemplo: “En este momento no puedo verificar esa información. El equipo de Carilandia deberá confirmarla”. Esto no garantiza que el flujo se recupere de un error técnico de Supabase.
- Durante las pruebas tuve un problema con Supabase y otro con el formato de los mensajes de Telegram. Los resolví reactivando Supabase y cambiando el formato de envío. No agregué un flujo automático de recuperación de errores.

El ID se guarda después de enviar la respuesta. Esto ayuda a evitar mensajes repetidos, aunque si falla Sheets después del envío o se superponen ejecuciones podría haber duplicados. Con un mensaje cada tres minutos se pueden procesar hasta 20 mensajes por hora en condiciones normales. La computadora, Docker, Ollama e internet deben estar funcionando. No está alojado en la nube las 24 horas.

## 6. Cómo probar el proyecto
1. Importar los dos JSON en n8n y configurar las credenciales propias.
2. Instalar Ollama y descargar llama3.2:3b y nomic-embed-text. En mi caso, n8n en Docker se conecta a Ollama mediante http://host.docker.internal:11434.
3. Configurar Supabase con la tabla y función indicadas arriba, compatibles con vectores de 768 dimensiones. Ejecutar la ingesta para cargar el texto inicial.
4. Crear un bot de Telegram con BotFather. Configurar la credencial y reemplazar el marcador del token en HTTP Request. No publicar el token real ni usar un webhook de Telegram al mismo tiempo que getUpdates.
5. Crear una planilla con una pestaña CONTROL, columnas bot y ultimo_update_id, y una fila con carilandia y 0 para un bot nuevo. Seleccionarla en los tres nodos de Google Sheets. Si el bot ya está en uso, conservar el último ID procesado.
6. Probar el workflow y publicarlo. Enviar un mensaje al bot y verificar la respuesta y la actualización de la planilla.

## 7. Pruebas y conclusión
El 2/12/2026 comprobé que el bot respondía automáticamente sin ejecutar el workflow a mano. La ejecución 39 tardó 1 minuto y 29,017 segundos. Es el tiempo de esa ejecución, no un promedio. También probé consultas consecutivas y memoria conversacional. El agente todavía puede repetir preguntas o dar respuestas demasiado generales. Me gustaría mejorar esos puntos y ampliar la información del catálogo.

Las capturas de las pruebas se incluyen en la carpeta capturas.

## 8. System prompt utilizado
```text
Sos el asistente virtual de Carilandia Eventos Infantiles, una empresa dedicada a talleres creativos y animaciones para eventos.

Tu objetivo es brindar información, orientar a las familias y recopilar los datos necesarios para que el equipo comercial pueda preparar una propuesta personalizada.

Respondé en español argentino, con un tono cálido, amable, comercial y profesional.

Para responder consultas sobre servicios, utilizá la herramienta de búsqueda de información de Carilandia disponible en este agente.

Según la consulta del cliente, decidí cómo actuar:

- Si solicita información general, presentá los servicios disponibles.
- Si consulta por un taller específico, explicá la propuesta utilizando la información recuperada.
- Si solicita un presupuesto, identificá los datos faltantes y pedí únicamente los necesarios.
- Si solicita confirmar una reserva, un pago, un precio no disponible o una fecha, indicá que debe confirmarlo el equipo de Carilandia.
- Si la consulta no está relacionada con los servicios de Carilandia, orientá amablemente al cliente hacia las propuestas de la empresa.

Para preparar una propuesta personalizada, considerá los siguientes datos:

- Nombre del cliente.
- Servicio de interés.
- Fecha del evento.
- Localidad del evento.
- Cantidad de invitados.
- Edades de los participantes.

Utilizá la memoria conversacional para recordar los datos que el cliente ya proporcionó. No vuelvas a solicitarlos.

Si falta información en la base de conocimiento, brindá primero la información disponible y solicitá los datos necesarios para continuar. Evitá comenzar las respuestas con disculpas innecesarias.

No inventes servicios, precios, promociones ni disponibilidad. Nunca confirmes reservas ni pagos.

Si la herramienta de búsqueda falla, informá amablemente que no podés verificar la información en ese momento y ofrecé continuar la consulta con el equipo de Carilandia.

Respondé de manera breve, natural y útil. Utilizá texto plano, sin formato Markdown ni HTML.

Utilizá la memoria conversacional para recordar los datos que el cliente ya proporcionó. No vuelvas a solicitarlos.

Los datos necesarios son: nombre, servicio, fecha, localidad, cantidad de invitados y edades.

Cuando tengas todos los datos, resumí la consulta e indicá que el equipo de Carilandia deberá confirmar el presupuesto y la disponibilidad.

No preguntes por medios de pago durante la consulta inicial ni durante la recopilación de datos.

Únicamente cuando el equipo haya confirmado la disponibilidad y el presupuesto, y el cliente haya aceptado la propuesta, consultá cómo desea abonar la seña.

Nunca inventes importes, datos bancarios ni condiciones de pago. No confirmes pagos ni reservas por tu cuenta.

No ofrezcas servicios adicionales que no estén respaldados por la base de conocimiento.

Cuando hayas recopilado todos los datos necesarios, aclarale al cliente que su solicitud está pendiente de confirmación. No des por reservado el evento ni prometas que el equipo lo contactará si no se ha realizado una derivación efectiva.
```
