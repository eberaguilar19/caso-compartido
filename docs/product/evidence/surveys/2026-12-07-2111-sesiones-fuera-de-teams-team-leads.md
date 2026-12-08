# Encuesta: sesiones de trabajo que salen de Teams — Team Leads del segmento

- **Oportunidad:** [La colaboración en vivo de las sesiones de trabajo se va fuera de Teams](../../opportunities/colaboracion-en-vivo-fuera-de-teams/brief.md)
- **Parte de un par:** esta encuesta mide el lado de quien conduce las sesiones. El lado del comprador lo mide [la encuesta a IT](2026-12-07-2111-sesiones-fuera-de-teams-it.md).
- **Límite del instrumento:** no hay trabajo cualitativo real previo con Team Leads; las opciones de respuesta salen de las personas sintéticas y del [research de mercado](../research/2026-12-07-2011-colaboracion-en-vivo-mercado.md). Por eso la encuesta mide solo comportamiento (qué pasa, cuántas veces, con qué herramienta), deja "Otra" abierta en cada lista y no pregunta ningún "por qué": eso queda para las entrevistas que recluta.

## Objetivos de aprendizaje

| Objetivo | Qué mide | Decisión que informa |
|---|---|---|
| O1. Tamaño del problema | Cuántas sesiones de trabajo de más de 5 personas se trabajan en otra herramienta durante la llamada, y de qué tipo son | Seguir o descartar la oportunidad en el segmento, y qué tipo de sesiones mirar primero |
| O2. Qué se va afuera | A qué herramientas se va el grupo y qué hace ahí (proponer, votar, priorizar, coeditar, actualizar tickets) | Qué tipo de alternativas entran a `/explore-solutions`: una pizarra genérica (espacio lleno según el research) o la facilitación estructurada (espacio vacío) |
| O3. Fricción de acceso | Cómo se abre la herramienta (pantalla compartida, enlace, dentro de Teams), cuántos participantes no pueden entrar o editar, y si hay externos | Si "entrar sin fricción" es el eje de la solución; aporta una medida declarada a la creencia de valor "las sesiones que se mudan rinden peor" |

## Respondentes

- **Perfil:** Team Leads y mandos medios que convocan y conducen sesiones de trabajo (refinamiento, planning, retro, workshop, revisión de diseño) de más de 5 personas, en cuentas Business Premium del sector tecnología.
- **El plan de Microsoft 365 no se pregunta:** los Team Leads no lo saben (Valentina: lo decide IT). Que la cuenta sea Business Premium del segmento lo asegura el canal in-product; las respuestas de comunidades no lo pueden verificar y se analizan aparte.
- **Duración estimada:** 5 preguntas de screening + 8 de contenido + 3 de opt-in, ~5 minutos.

**Texto de introducción para el respondente:** "Llamamos *sesión de trabajo* a una reunión en la que el grupo produce algo juntos —prioriza, estima, decide, diseña o arma un plan—, no a una en la que solo escucha una presentación."

## Screening

S1. En el último mes, ¿cuántas sesiones de trabajo con más de 5 personas convocaste o condujiste? [opción única]
   - Ninguna
   - 1
   - 2 o 3
   - 4 a 8
   - Más de 8
   → descalifica si "Ninguna" o "1"
   > Objetivo: screening (conduce sesiones de más de 5 con frecuencia)

S2. ¿Con qué herramientas de videollamada hiciste esas sesiones? [opción múltiple]
   - Microsoft Teams
   - Zoom
   - Google Meet
   - Webex
   - Slack (huddles)
   - Presencial, sin videollamada
   - Otra
   → descalifica si no marca "Microsoft Teams"
   > Objetivo: screening (conduce en Teams). Quien marca Teams y otra herramienta califica; la combinación es un dato de contexto.

S3. ¿Cuál es el sector principal de tu empresa? [opción única]
   - Software o SaaS
   - Servicios de tecnología o de IT
   - Fintech u otra empresa de base tecnológica
   - Telecomunicaciones
   - Servicios financieros tradicionales
   - Retail o consumo masivo
   - Industria o manufactura
   - Salud
   - Sector público o educación
   - Otro
   → descalifica si no es una de las tres primeras
   > Objetivo: screening (sector tecnología)

S4. ¿Cuántas personas trabajan en tu empresa? [opción única]
   - Menos de 100
   - 100 a 499
   - 500 a 999
   - 1.000 a 4.999
   - 5.000 o más
   - No sé
   → descalifica si "Menos de 100"
   > Objetivo: screening (tamaño) y corte

S5. ¿En cuántos países tiene empleados tu empresa? [opción única]
   - 1
   - 2
   - 3 o más
   - No sé
   > Objetivo: corte (3+ países), no descalifica

## Preguntas

Q1. En el último mes, ¿alguna de tus sesiones de trabajo tuvo participantes de fuera de tu empresa (clientes, proveedores, consultores)? [opción única]
   - Sí, la mayoría
   - Sí, algunas
   - Ninguna
   > Objetivo: O3 (corte por presencia de externos)

Q2. De las sesiones de trabajo del último mes que hiciste por Teams, ¿en cuántas el grupo trabajó junto en alguna herramienta (una pizarra, un documento, un tablero, un gestor de tickets) mientras seguía en la llamada? [opción única]
   - Ninguna
   - Menos de la mitad
   - Alrededor de la mitad
   - Más de la mitad
   - Todas
   > Objetivo: O1. Si marca "Ninguna", salta a Q8.

Q3. ¿Qué tipo de sesiones fueron? [opción múltiple]
   - Refinamiento o estimación
   - Planning
   - Retrospectiva
   - Workshop o ideación
   - Revisión de diseño
   - Revisión de resultados o de un dashboard
   - Otra (¿cuál?)
   > Objetivo: O1 (qué sesiones mirar primero)

Q4. En esas sesiones, ¿en qué herramientas trabajó el grupo? [opción múltiple]
   - Miro
   - Mural
   - FigJam
   - Lucidspark
   - Microsoft Whiteboard
   - Jira, Azure DevOps u otro gestor de tickets
   - Google Docs, Sheets o Slides
   - Notion o Confluence
   - Word, Excel, PowerPoint o Loop de Microsoft 365
   - Power BI, Looker u otro dashboard
   - Otra (¿cuál?)
   > Objetivo: O2. Define el corte de la n objetivo: "sale a Miro, Mural o FigJam" si marca alguna de las tres; "no sale" si no marca ninguna o si respondió "Ninguna" en Q2.

Q5. ¿Qué hizo el grupo en esas herramientas? [opción múltiple]
   - Proponer ideas o escribir notas
   - Votar o priorizar
   - Estimar
   - Editar juntos un documento
   - Dibujar o diagramar
   - Actualizar tickets o un tablero
   - Registrar decisiones y próximos pasos
   - Revisar datos o un dashboard
   - Otro (¿qué?)
   > Objetivo: O2 (pizarra genérica o facilitación: votar, priorizar, estimar)

Q6. En la última sesión en la que el grupo trabajó en una de esas herramientas, ¿cómo la usó el resto del grupo? [opción única]
   - Una persona compartió pantalla y el resto miró
   - Se compartió el enlace en el chat y cada uno la abrió por su cuenta
   - Se abrió dentro de la reunión de Teams (en el escenario compartido o como pestaña)
   - Una mezcla de las anteriores
   - Otro (¿cómo?)
   > Objetivo: O3. Mide cuánto se usan hoy las integraciones dentro de Teams que el research encontró disponibles desde 2021.

Q7. En esa misma sesión, ¿cuántos participantes no pudieron entrar o editar en la herramienta (por falta de cuenta, de permisos o de acceso)? [opción única]
   - Ninguno
   - 1
   - 2 o 3
   - 4 o más
   - No sé
   > Objetivo: O3 (medida declarada de "una parte de los participantes no puede editar")

Q8. En la última sesión de trabajo de más de 5 personas que condujiste, ¿qué fue lo más difícil? [abierta, opcional]
   > Objetivo: O1–O3. Se codifica por temas; no menciona Teams ni herramientas para no inducir la respuesta. Si la colaboración en vivo no aparece entre los temas, es un dato contra la oportunidad.

## Screening + opt-in (reclutamiento para entrevistas)

Las entrevistas a Team Leads de la agenda del brief (para el 2027-01-22) se reclutan acá. Van primero quienes contradicen las creencias: quienes no salen de Teams o quienes abren la herramienta dentro de la reunión sin problemas de acceso.

R1. En esas sesiones, ¿quién elige en qué herramienta trabaja el grupo? [opción única]
   - Yo
   - Otra persona del equipo
   - Viene definido por la empresa o por el proceso del equipo
   - Depende de la sesión
   → no es candidato si "Otra persona del equipo"
R2. ¿Aceptarías una conversación de 30 minutos sobre tus sesiones de trabajo? [sí / no, opcional]
R3. Si respondiste que sí, ¿cómo podemos contactarte? [abierta, opcional; visible solo si R2 = sí]

## Distribución

| Canal | A quién llega | Alcance aprox. | Enlace |
|---|---|---|---|
| Invitación in-product en Teams, enlace A: organizadores de reuniones de más de 5 personas en cuentas del segmento donde en el último mes se compartió un enlace a Miro, Mural o FigJam | Team Leads del segmento que ya sacan sesiones de Teams. Canal propio: llega solo a quien todavía conduce en Teams y responde avisos dentro del producto; deja afuera a quien ya conduce en Zoom o Meet | unknown (conteo por telemetría) | enlace A |
| Invitación in-product en Teams, enlace B: organizadores de reuniones de más de 5 personas en cuentas del segmento sin ese enlace | Team Leads del segmento que no sacan sesiones, o que lo hacen compartiendo pantalla sin pegar el enlace (la telemetría no los ve); por eso el corte del análisis lo da Q4, no el enlace | unknown (conteo por telemetría) | enlace B |
| Comunidades de Engineering Managers y comunidades ágiles (pendientes de nombrar) | Team Leads que no pasan por Microsoft. Sobrerrepresenta managers activos en comunidades; muchos no usan Teams (S2 los descalifica) y no se puede verificar que su cuenta sea Business Premium: se analizan aparte | unknown | enlace C |

- **n objetivo:** 30 calificados que en el último mes llevaron alguna sesión a Miro, Mural o FigJam y 30 que no (corte de Q4): 60 en total. Por debajo de 30 por grupo, los resultados son direccionales.
- **Viabilidad de la n:** no se puede validar todavía. El segmento tiene 2,1 millones de licencias (`unverified`, cifra del brief), pero no se sabe cuántas son de organizadores de reuniones de más de 5; el conteo de telemetría lo resuelve antes de publicar.
- **Pendiente antes de publicar:** aprobación de privacidad para segmentar la invitación por telemetría (enlaces compartidos en el chat de reunión), el conteo de organizadores por enlace y los nombres de las comunidades.
- **Publicación:** a más tardar el 2026-12-11, para que la primera revisión tenga datos.
- **Primera revisión:** 2026-12-18. Con los primeros opt-ins se empiezan a agendar entrevistas.
- **Cierre:** 2027-01-08. Las fiestas van a bajar la tasa de respuesta entre el 2026-12-22 y el 2027-01-02.
