# Encuesta: pizarras externas, gasto y licencias — comprador de IT del segmento

- **Oportunidad:** [La colaboración en vivo de las sesiones de trabajo se va fuera de Teams](../../opportunities/colaboracion-en-vivo-fuera-de-teams/brief.md) (agenda de investigación, fila de viabilidad, instrumento 3)
- **Parte de un par:** esta encuesta mide el lado del comprador. El lado de quien conduce las sesiones lo mide [la encuesta a Team Leads](2026-12-07-2111-sesiones-fuera-de-teams-team-leads.md).
- **Base:** las preguntas pendientes de [docs/product/evidence/research/2026-12-07-2011-colaboracion-en-vivo-mercado.md](../research/2026-12-07-2011-colaboracion-en-vivo-mercado.md), sección "Qué sigue necesitando research primario".

## Objetivos de aprendizaje

| Objetivo | Qué mide | Decisión que informa |
|---|---|---|
| O1. Gasto en pizarras | Si la organización paga Miro, Mural, FigJam o Lucidspark, en qué plan y qué parte de los usuarios tiene asiento pago | Si el argumento de ahorro sobrevive en algún grupo de cuentas (equilibrio: más del 40% de usuarios con Miro Business, más del 44% con Mural Business) o sale del caso de negocio del upgrade |
| O2. Control del gasto | Quién paga cada pizarra (IT o las áreas), si IT detecta uso no aprobado y qué hace, con qué argumento justifica IT la renovación | Si el argumento de venta del upgrade a Max es riesgo y gobierno en lugar de ahorro |
| O3. Mezcla de licencias Microsoft | Si la cuenta tiene solo Business Premium o lo combina con E3/E5, Teams Premium, Copilot o Max | Si el recorte del segmento se sostiene (tope de 300 usuarios de Business Premium) y contra qué compite Max por presupuesto |
| O4. Política de apps en Teams | Si las apps de Miro, Mural o FigJam están permitidas, con aprobación o bloqueadas dentro de Teams | Si la fricción de acceso en las sesiones es una política de IT; insumo para las entrevistas a Team Leads |

## Respondentes

- **Perfil:** quien decide o recomienda el plan de Microsoft 365 y su renovación (IT Director, Gerente de IT, Head of Workplace) en cuentas Business Premium del sector tecnología con 100+ licencias, operación en 3+ países y facturación > USD 100M.
- **Screening estricto, por decisión del PM:** países y facturación filtran, no solo cortan. Riesgo: el research mostró que el segmento del brief choca con el tope de 300 usuarios de Business Premium, así que la muestra calificada puede salir chica. La tasa de descalificación por S4–S6 es en sí un dato sobre el recorte del segmento: reportarla en el análisis.
- **Duración estimada:** 6 preguntas de screening + 7 de contenido + 3 de opt-in, ~5 minutos.

## Screening

S1. ¿Cuál es tu participación en la elección del plan de Microsoft 365 de tu organización y en su renovación? [opción única]
   - Decido
   - Recomiendo o influyo en la decisión
   - Administro las licencias, pero la decisión la toma otra persona
   - No participo
   → descalifica si "Administro las licencias…" o "No participo". Mensaje de salida: "Gracias. Si quien decide es otra persona de tu organización, te agradecemos que le reenvíes este enlace."
   > Objetivo: screening (perfil de comprador)

S2. ¿Cuál es el sector principal de tu organización? [opción única]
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

S3. ¿Cuántas licencias de Microsoft 365 tiene tu organización en total? [opción única]
   - Menos de 100
   - 100 a 300
   - 301 a 1.000
   - 1.001 a 5.000
   - Más de 5.000
   - No sé
   → descalifica si "Menos de 100" o "No sé"
   > Objetivo: screening (100+ licencias) y corte por tamaño; el corte 300 / 301+ coincide con el tope de Business Premium (O3)

S4. ¿Qué planes y complementos de Microsoft 365 tiene contratados tu organización hoy? [opción múltiple]
   - Business Basic
   - Business Standard
   - Business Premium
   - Business Max
   - E3
   - E5
   - F1 o F3 (trabajadores de primera línea)
   - Teams Premium
   - Microsoft 365 Copilot
   - Otro
   - No sé
   → descalifica si no marca "Business Premium"
   > Objetivo: screening (Business Premium) y O3 (mezcla de licencias)

S5. ¿En cuántos países tiene empleados propios tu organización? [opción única]
   - 1
   - 2
   - 3 a 5
   - 6 o más
   → descalifica si "1" o "2"
   > Objetivo: screening (3+ países)

S6. ¿Cuál es la facturación anual aproximada de tu organización? [opción única]
   - Menos de USD 100 millones
   - USD 100 a 500 millones
   - USD 501 a 1.000 millones
   - Más de USD 1.000 millones
   - No sé o prefiero no responder
   → descalifica si "Menos de USD 100 millones" o "No sé o prefiero no responder"
   > Objetivo: screening (facturación > USD 100M)

## Preguntas

Q1. En los últimos 12 meses, ¿cuáles de estas herramientas de pizarra o colaboración visual se usaron en tu organización, aunque sea en un solo equipo? [opción múltiple]
   - Miro
   - Mural
   - FigJam
   - Lucidspark
   - Microsoft Whiteboard
   - Otra (¿cuál?)
   - Ninguna
   - No sé
   > Objetivo: O1. Si marca "Ninguna" o "No sé", salta a Q4.

Q2. Para cada herramienta que marcaste, ¿cómo se paga hoy? [matriz: una fila por herramienta marcada en Q1, excepto Microsoft Whiteboard; una opción por fila]
   - Contrato corporativo gestionado por IT, plan Enterprise
   - Contrato corporativo gestionado por IT, otro plan (Business, Team, Starter)
   - La paga un área o un equipo con su propio presupuesto o con tarjeta
   - Se usa en el plan gratuito
   - Los empleados usan cuentas personales
   - No sé
   > Objetivo: O1 (plan) y O2 (quién paga). Define el corte de la n objetivo: "IT paga" si alguna fila es contrato corporativo; "áreas o gratis" si ninguna lo es. Un "No sé" de IT es en sí un hallazgo de O2.

Q3. Aproximadamente, ¿qué parte de los usuarios de Microsoft 365 de tu organización tiene un asiento pago (no gratuito) de alguna de esas herramientas, lo pague quien lo pague? [opción única]
   - Menos del 10%
   - 10% a 24%
   - 25% a 39%
   - 40% a 59%
   - 60% o más
   - No sé
   > Objetivo: O1. Los rangos cortan en 40%, el umbral de equilibrio contra Miro Business.

Q4. En los últimos 12 meses, ¿qué pasó cuando IT detectó equipos usando una herramienta de pizarra no aprobada o con cuentas personales? [opción múltiple]
   - No detectamos ningún caso
   - No tenemos forma de detectarlo
   - Lo detectamos y no hicimos nada
   - Pedimos que dejaran de usarla
   - Bloqueamos la herramienta
   - La aprobamos y la pasamos a un contrato corporativo
   - La reemplazamos por una herramienta de Microsoft 365
   - Otro (¿qué?)
   > Objetivo: O2 (control y respuesta de IT al uso no aprobado)

Q5. Hoy, ¿cómo están configuradas en Teams las apps de Miro, Mural o FigJam? [opción única]
   - Permitidas para todos los usuarios
   - Permitidas solo con aprobación de IT
   - Bloqueadas
   - No las configuramos: quedan como vienen por defecto
   - No sé
   > Objetivo: O4

Q6. En la última renovación de Microsoft 365, ¿con qué argumentos se justificó el costo ante finanzas o la dirección? [opción múltiple]
   - Seguridad, cumplimiento o auditoría
   - Ahorro por reemplazar otras herramientas
   - Funciones que pedían los equipos
   - Inteligencia artificial (Copilot)
   - No hizo falta justificarlo
   - Otro (¿cuál?)
   - No participé de esa parte
   > Objetivo: O2 (qué argumento ya funciona hoy ante finanzas: ahorro o riesgo)

Q7. ¿Qué es lo más difícil de gestionar de las herramientas de colaboración que los equipos usan fuera de Microsoft 365? [abierta, opcional]
   > Objetivo: O2 y O4. Se codifica por temas; los relatos concretos marcan candidatos a entrevista.

## Screening + opt-in (reclutamiento para entrevistas)

Las entrevistas a IT de la agenda del brief (5–8, para el 2027-01-22) se reclutan acá.

R1. ¿Participaste personalmente de la última renovación de Microsoft 365 de tu organización? [sí / no]
   → no es candidato si "no"
R2. ¿Aceptarías una conversación de 30 minutos sobre cómo tu organización elige y gestiona estas herramientas? [sí / no, opcional]
R3. Si respondiste que sí, ¿cómo podemos contactarte? [abierta, opcional; visible solo si R2 = sí]

## Distribución

| Canal | A quién llega | Alcance aprox. | Enlace |
|---|---|---|---|
| Message center del Microsoft 365 admin center, dirigido a las cuentas del segmento | Admins de las cuentas del segmento; no siempre quien decide la compra, por eso S1 descalifica a quien solo administra y le pide reenviar. Canal propio: sobrerrepresenta cuentas atentas a Microsoft y con buena relación | 12.400 cuentas (`unverified`, cifra del brief) | enlace 1 |
| Panel B2B de decisores de IT, filtrado por sector, tamaño y Microsoft 365 (proveedor pendiente de nombrar) | Compradores de IT que no leen los mensajes de Microsoft; complementa a los canales propios. Sesgo: respondentes profesionales que contestan por incentivo | unknown | enlace 2 |
| Account managers y partners CSP: invitación personal | Quien decide en cuentas con account manager o partner asignado. Canal propio: sobrerrepresenta cuentas grandes y en plena renovación, justo las que ya hablan de Max | unknown | enlace 3 |
| Microsoft Tech Community y grupos de LinkedIn de admins de Microsoft 365 (grupos pendientes de nombrar) | Admins técnicos entusiastas de Microsoft más que compradores; difícil de filtrar por segmento, el screening descarta a muchos | unknown | enlace 4 |

- **n objetivo:** 30 calificados donde IT paga alguna pizarra con contrato corporativo y 30 donde la pagan las áreas o se usa gratis (corte de Q2): 60 en total. Por debajo de 30 por grupo, los resultados son direccionales.
- **Viabilidad de la n:** solo el message center tiene alcance conocido. Escenario: a un 1% de respuesta, 12.400 cuentas dan unas 124 respuestas antes del screening; si el screening estricto descarta más de la mitad, no se llega a 60. Además, el grupo "IT paga" puede ser minoritario (Zylo 2026: las áreas controlan el 81% del gasto SaaS); si a la primera revisión no se acerca a 30, el panel es el canal para completarlo.
- **Pendiente antes de publicar:** nombrar el proveedor del panel y los grupos de LinkedIn.
- **Publicación:** a más tardar el 2026-12-11, para que la primera revisión tenga datos.
- **Primera revisión:** 2026-12-18. Con los primeros opt-ins se empiezan a agendar entrevistas.
- **Cierre:** 2027-01-08. Las fiestas van a bajar la tasa de respuesta entre el 2026-12-22 y el 2027-01-02.
