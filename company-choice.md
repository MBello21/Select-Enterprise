# Proyecto

## Elección

He elegido TrackFlow porque sus problemas se parecen a los que veo cada día. Trabajo como coordinador en un centro de conservación de carreteras que opera 24 horas, donde tambien desarrollo herramientas internas, entre ellas un sistema propio de seguimiento GPS de vehículos. Conozco de primera mano lo que supone tener los datos repartidos en sistemas que no se comunican. Con este proyecto quiero dar el paso a la ingeniería de IA, con agentes, RAG y clasificación de imagenes, y construir soluciones fiables que pueda aplicar después en mi trabajo.

## Departamentos que me resultan más interesantes

- **Experiencia del Cliente**: El 80% de las consultas podrían resolverse o mejor dicho responderse automaticamente y no hay cobertura fuera del horario de oficina. Trabajo en un centro que opera 24 horas como mencione en la [Elección](#elección) y sé lo que supone que la información no esté disponible cuando hace falta.

- **Última milla y Gestión de Transportistas**: Hay que unificar el seguimiento de X transportistas que hoy se consultan uno a uno. Seaparece al sistema de seguimiento GPS de vehículos que he desarrollado en mi centro de trabajo.

## Reto de IA

Un agente de primera línea que resuelva consultas de seguimiento y devoluciones. Consultaria el estado real de envío, respondería sobre las políticas citando la fuente y pasaría el caso a una persona cuando no tenga la información suficiente. Me interesa sobre todo conseguir que sea fiable y no invente respuestas, y poder medirlo.

## Mi idea de Agente de IA

Un agente de primera línea para Experiencia del Cliente que responda a cualquier hora las consultas repetitivas sobre envíos y devoluciones.

**Qué haría**

- Entender qué necesita el cliente: saber dónde está su paquete, devolver un producto o comunicar una incidencia.
- Consultar el estado real del envío, sin importar qué transportista lo lleve.
- Responder dudas sobre las políticas, indicando de qué documento sale la respuesta.
- Pasar la conversación a una persona cuando no tenga información suficiente o el cliente esté molesto.

**Qué información necesitaría**

- El número de pedido o de seguimiento, y un dato para comprobar que es el cliente.
- El estado de los envíos de los 8 transportistas.
- El estado de las devoluciones y las reglas de cada marca.
- Las políticas de envío y devolución.

**Qué produciría o desencadenaría**

- Una respuesta clara para el cliente.
- Una incidencia abierta si el paquete está perdido o retrasado.
- Un resumen del caso para el agente humano, para que el cliente no tenga que repetirlo todo.

**Límites:** no inventaría respuestas ni aprobaría reembolsos por su cuenta. Mediría su éxito por las consultas bien resueltas sin ayuda, las respuestas incorrectas y los casos derivados a una persona.
