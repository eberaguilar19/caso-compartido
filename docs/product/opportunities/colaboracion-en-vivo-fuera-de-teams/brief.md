---
created: 2026-12-07 19:29
status: framed
segment: Team Leads y mandos medios que conducen sesiones de trabajo de más de 5 personas en cuentas Business Premium del sector tecnología (100+ licencias, 3+ países, facturación > USD 100M)
personas: valentina-rios, martin-sosa, jorge-mendez, laura-paz
---

# Oportunidad: la colaboración en vivo de las sesiones de trabajo se va fuera de Teams

En las cuentas Business Premium del sector tecnología, los Team Leads que conducen sesiones de trabajo de más de 5 personas terminan colaborando en Miro, Mural o FigJam —una persona comparte pantalla, el resto mira o queda afuera, y la actividad en Teams cae mientras dura—; importa ahora porque es la tercera categoría de pedidos del segmento (4.700 en 12 meses), aparece en las conversaciones de renovación de Max y la dirección presenta novedades en CollabCon en 5 meses.

## Segmento y personas

Segmento: 12.400 cuentas, 2,1 millones de licencias (`unverified`, dicho por el PM). Equipos distribuidos, remotos o híbridos; las reuniones las convocan y conducen Team Leads y mandos medios.

- Valentina Ríos (primary) — sufre el problema. En refinamiento el trabajo pasa en Jira y FigJam; Teams es "la ventana del video" y la reunión se frena cuando alguien no tiene acceso. Encaja en el segmento (software B2B, 400 licencias), con la duda de si opera en 3 o más países.
- Martín Sosa (secondary) — sufre el problema como presentador: comparte el link del dashboard y la mitad no lo abre. Encaja en el segmento (fintech, 900 licencias).
- Jorge Méndez (tertiary) — no sufre el problema. Es la voz del comprador de IT (shadow IT, presupuesto de licencias) y es del sector tecnología, pero sigue fuera del segmento: una sola sede en una ciudad intermedia, sin operación en 3 o más países ni facturación declarada. Su evidencia sobre viabilidad se acerca al segmento, pero no se transfiere directo a un IT multinacional.
- Laura Paz (negative) — consultora independiente de tecnología, invitada externa sin licencia. Sufre una variante (no accede a los archivos que viven en el SharePoint del cliente), pero queda fuera de alcance.
- Faltante: el comprador de IT del segmento — IT Director de una tecnológica multinacional (3 o más países, facturación > USD 100M) en Business Premium. Es quien responde la creencia de viabilidad y nadie del set lo representa → `/generate-personas`.

## Señales

| Señal | Procedencia | Fuente |
|---|---|---|
| En el 38% de las reuniones del segmento con más de 5 participantes se comparte un enlace a Miro, Mural o FigJam; mientras dura, la actividad en Teams cae | unverified | telemetría, dicha por el PM; sin export en el repo |
| Whiteboard se abre en el 6% de las reuniones del segmento; en la mitad, se cierra antes de los 2 minutos | unverified | telemetría, dicha por el PM |
| El 22% de los comentarios negativos post-reunión del segmento menciona la colaboración en vivo ("para hacer algo juntos terminamos en otra herramienta", "la pizarra es difícil de encontrar y nadie la usa") | unverified | encuesta post-reunión, dicha por el PM; sin n |
| "Colaboración durante reuniones" es la 3.ª categoría del portal de feedback: 4.700 solicitudes del segmento en 12 meses | unverified | portal de feedback, dicho por el PM |
| "Colaboración" aparece en las conversaciones de renovación sobre Max en cuentas grandes | unverified | ventas, dicho por el PM; sin conteo |
| Upgrade de Premium a Max: 3,1% de las cuentas del segmento en 12 meses | unverified | dicho por el PM |
| Total de cuentas: en el 29% de las reuniones de más de 5 se comparte un enlace externo; Whiteboard 5%, notas 8%, compartir pantalla 67% | unverified | brief del caso AFPM (docs/product/overview.md) |
| Total de cuentas: el 19% de los comentarios negativos post-reunión es sobre colaboración durante la reunión | unverified | brief del caso AFPM (docs/product/overview.md) |
| Total de cuentas: "el equipo ya usa otras herramientas" es el 3.er motivo de baja de plan o no renovación | unverified | brief del caso AFPM (docs/product/overview.md) |
| La reunión de refinamiento se frena cuando alguien no tiene acceso a la herramienta externa | synthetic | docs/product/personas/valentina-rios.md |
| La mitad no abre el link del dashboard compartido en el chat de la reunión | synthetic | docs/product/personas/martin-sosa.md |
| IT descubre equipos usando Miro, Notion o Slack con cuentas personales | synthetic | docs/product/personas/jorge-mendez.md (fuera del segmento) |

Ninguna señal es `real` todavía: las del segmento tienen fuente nombrada pero no archivo. Pasan a `real` (telemetría, portal) y a `survey` (encuesta, con n) cuando el export esté en `docs/product/evidence/data/`. Ninguna mide el costo del problema en el segmento: minutos perdidos o participantes que quedan afuera.

## Resultado de negocio

- Principal: tasa de upgrade de Premium a Max en el segmento. Base: 3,1% de las cuentas en 12 meses (≈384 cuentas).
- Métricas que mira la dirección para el segmento: tasa de upgrade a Max, retención en la renovación, ingreso por licencia.
- Orden de magnitud, derivado de cifras `unverified` y con un supuesto (la cuenta sube completa, ≈169 licencias promedio): cada punto porcentual adicional de cuentas en Max ≈ USD 2M/año. Recuperar el presupuesto de USD 5M en un año exige ≈ +2,5 pp (≈310 cuentas más). Si las cuentas suben solo parte de sus licencias, estas cifras bajan.

## Restricciones

- Presupuesto máximo: USD 5M.
- Fecha: las novedades se presentan en CollabCon, en 5 meses (≈ mayo de 2027; fecha exacta no registrada).
- Límites para cualquier solución: facilidad de uso, accesibilidad, compatibilidad con Microsoft 365, privacidad y seguridad corporativas, tiempo real, impacto mínimo en el rendimiento de la reunión.
- Del overview: IT compra y despliega (el Team Lead no elige); precio de Max fijo en USD 8/usuario/mes; los archivos de Teams viven en SharePoint.

## Creencias

Referencias a `docs/product/overview.md`, el registro único.

- [opportunity: colaboracion-en-vivo-fuera-de-teams] [value] En el segmento Business Premium tecnología, las sesiones de más de 5 personas que se mudan a Miro, Mural o FigJam rinden peor que las que no: más comentarios negativos sobre colaboración y una parte de los participantes que no sigue el enlace o no puede editar.
- [opportunity: colaboracion-en-vivo-fuera-de-teams] [viability] En el segmento Business Premium tecnología, el comprador de IT sube de Premium a Max si eso le permite dar de baja o contener Miro, Mural o FigJam: reducir el gasto y el riesgo de las herramientas externas pesa en su decisión de upgrade, aunque los Team Leads no participen de ella.
- [product] [viability] IT elige el plan por costo y cobertura de licencias, sin consultar a los Team Leads — base de la creencia de viabilidad: esta oportunidad la asume en lugar de contradecirla.
- [product] [viability] Las cuentas que bajan de plan citan "funciones que no usamos" refiriéndose sobre todo a las capacidades avanzadas de reunión de Max — riesgo para la retención después del upgrade.
- [product] [value] Los Team Leads colaboran en herramientas externas durante la reunión porque el trabajo ya vive ahí antes y después — tensionada: el abandono de Whiteboard antes de los 2 minutos y "la pizarra es difícil de encontrar" sugieren que la herramienta nativa también pierde por sí misma.

## Agenda de investigación

Fechas propuestas hacia atrás desde CollabCon: para presentar algo en mayo, la decisión de qué explorar tiene que estar a fines de enero.

| Creencia                                                                | Instrumento                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Decisión que destraba                                                                                      | Para cuándo                                                      |
| ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| [opportunity] [value] Las sesiones que se mudan rinden peor             | Datos del producto: comparar reuniones del segmento de más de 5 con y sin enlace a Miro, Mural o FigJam (comentarios negativos de colaboración, caída de actividad, duración). Bajar a `docs/product/evidence/data/` el export del portal y de la encuesta, con n                                                                                                                                                                                                        | Seguir o descartar la oportunidad                                                                          | 2026-12-18                                                       |
| [opportunity] [viability] IT consolida herramientas                     | 1) Datos: motivos registrados en las 384 cuentas que subieron a Max, y si subió la cuenta completa o una parte. 2) `/research-market`: consolidación de herramientas de colaboración en compradores de IT de tecnológicas. 3) `/design-survey` a IT del segmento: ¿pagan Miro, Mural o FigJam de forma corporativa o los equipos usan cuentas personales? 4) `/design-interview` con 5–8 compradores de IT del segmento, reclutados entre quienes acepten en la encuesta | Si la oportunidad puede mover el upgrade, con qué argumento (ahorro o seguridad) y si justifica los USD 5M | Datos y research: 2026-12-18; encuesta y entrevistas: 2027-01-22 |
| [product] [viability] IT elige por costo sin consultar a los Team Leads | Las mismas entrevistas a IT, con una pregunta más                                                                                                                                                                                                                                                                                                                                                                                                                        | Si el pedido de los Team Leads tiene algún canal hacia la decisión de compra                               | 2027-01-22                                                       |
| [product] [value] Colaboran afuera porque el trabajo ya vive ahí        | `/design-interview` con Team Leads del segmento: dónde vive el material antes, durante y después de la sesión; por qué se abandona Whiteboard                                                                                                                                                                                                                                                                                                                            | Qué tipo de alternativas entran a `/explore-solutions`                                                     | 2027-01-22                                                       |

## Ideas candidatas (sin evaluar)

- Herramientas colaborativas integradas en la reunión (el pedido tal como llegó)
- Editar un documento entre varios durante la llamada (pedido del portal)
- Votar o priorizar en vivo (pedido del portal)
- Hacer la sesión de trabajo completa sin salir de Teams (pedido del portal)
- Un Whiteboard más fácil de encontrar (derivado de un comentario de la encuesta)

## Fuera de esta oportunidad

- Decisiones dispersas después de la reunión: el Team Lead pierde 20–30 minutos reconstruyendo lo acordado (Valentina, synthetic) y la encuesta lo repite ("pierdo tiempo pasando lo que decidimos a un documento después"). Es otro problema, del después; candidato a su propio `/frame-opportunity`.
