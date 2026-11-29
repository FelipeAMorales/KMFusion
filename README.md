# Mycelium · Onboarding inteligente y resolución de tickets

![Estado: prototipo](https://img.shields.io/badge/estado-prototipo-387C58)
![Hackathon](https://img.shields.io/badge/contexto-hackathon-254C39)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Licencia por definir](https://img.shields.io/badge/licencia-por%20definir-lightgrey)

> **Del conocimiento disperso a decisiones accionables.** Prototipo no-code/low-code desarrollado para una hackatón centrada en Mycelium. Muestra cómo una empresa puede configurar su espacio de conocimiento, autorizar fuentes y recibir hallazgos relevantes; además, representa un caso de Ingeniería en el que una pregunta cotidiana desencadena diagnóstico, descubrimiento de un cuello de botella, comparación de escenarios, un piloto supervisado y la evaluación de una resolución parcial.

**Importante:** este repositorio contiene una **demostración con datos ficticios**. No consulta realmente Jira, GitHub, Jenkins, Slack o Google Drive, no ejecuta cambios en sistemas externos y no utiliza modelos de IA para realizar los análisis presentados. Las respuestas y métricas siguen reglas y conjuntos de datos simulados. No es una implementación del producto comercial de Mycelium.

## 🎯 Problema y propuesta

En los equipos de Ingeniería, la información suele quedar distribuida entre tickets, repositorios, despliegues, documentos y conversaciones. Esta fragmentación dificulta saber qué ocurre, detectar dependencias y tomar decisiones basadas en evidencia.

El prototipo explora dos momentos complementarios:

1. **Onboarding inteligente:** Myko conoce al responsable, sus prioridades y herramientas; la empresa revisa permisos; Mycelium presenta una *Radiografía Inteligente* que identifica posibles patrones relevantes sin esperar a que el usuario formule una pregunta específica.
2. **Caso de uso de tickets acumulados:** una persona pregunta «**Los tickets se nos están acumulando, ¿qué está pasando?**». Mycelium investiga, revela un posible cuello de botella en la validación, compara alternativas y acompaña un piloto hasta una **mejora parcial medible en la simulación**.

El valor propuesto no consiste únicamente en responder consultas, sino en **conectar contexto, descubrir problemas no evidentes, explorar soluciones y acompañar decisiones con supervisión humana**.

## 🖥️ Demostración

- **[Abrir demostración del proyecto](https://id-preview--52d9e69e-6d95-4cb0-b499-ce3f2c56c31a.lovable.app/)**
- **[Ir al caso de uso: tickets acumulados](https://id-preview--52d9e69e-6d95-4cb0-b499-ce3f2c56c31a.lovable.app/casos/tickets)**
- **[Editar el prototipo en Lovable](https://lovable.dev/projects/52d9e69e-6d95-4cb0-b499-ce3f2c56c31a)** (requiere acceso al proyecto).

> El primer enlace es una **vista previa de Lovable**, no una URL pública publicada de forma independiente. Su acceso puede depender de los permisos de la cuenta. Para el pitch, se recomienda publicar el proyecto y reemplazar la URL por la versión pública.

### Capturas del prototipo

![Entrevista de Myko](docs/screenshots/entrevista-myko.png)
![Radiografía Inteligente](docs/screenshots/radiografia.png)
![Caso de uso: simulación](docs/screenshots/tickets-escenarios.png)
![Caso de uso: resultados](docs/screenshots/tickets-resultados.png)


## ✨ Funcionalidades demostradas

### 1. Onboarding y Radiografía Inteligente

El recorrido principal comprende **14 pantallas**:

| Etapas | Experiencia |
| --- | --- |
| 01–02 | Bienvenida y entrevista conversacional de Myko, con preguntas adaptativas. |
| 03–04 | Caracterización de Ingeniería y selección/conexión **simulada** de herramientas. |
| 05–06 | Revisión de permisos con Amanita y mapa de conocimiento. |
| 07–08 | Análisis inicial y Radiografía Inteligente con cuatro hallazgos. |
| 09–11 | Correlaciones, evidencia y recomendaciones de Cordy. |
| 12 | Dependencia crítica de conocimiento. |
| 13 | Cuellos de botella operacionales. |
| 14 | Oportunidades de automatización priorizadas. |

La Radiografía explora cuatro líneas: incidentes aparentemente independientes, concentración de conocimiento, retrasos operacionales y automatización. Se distingue entre **observaciones simuladas**, **hipótesis por validar** y **acciones que requieren aprobación**.

### 2. Caso de uso 1 · Tickets acumulados

**Pregunta inicial del usuario:**

> Los tickets se nos están acumulando, ¿qué está pasando?

El caso tiene **ocho etapas navegables**:

| # | Etapa | Qué demuestra |
| --- | --- | --- |
| 1 | Inicio de la conversación | Pregunta habitual del responsable de Ingeniería. |
| 2 | Investigación | Consulta y correlación **simuladas** de Jira, GitHub, Jenkins y Slack. |
| 3 | Diagnóstico inicial | Comparación de tickets recibidos, resueltos y acumulación neta. |
| 4 | Evidencia del cuello de botella | Análisis de tiempos por fase y concentración de validaciones. |
| 5 | Simulación de escenarios | Comparación de operación actual, validación por criticidad y redistribución de capacidad. |
| 6 | Plan y aprobación | Propuesta de piloto con participación de Cordy, Bolete y Amanita; aprobación humana dentro de la demostración. |
| 7 | Ejecución y seguimiento | Representación del avance y métricas del piloto. |
| 8 | Resolución parcial verificada | Comparación ficticia del antes y después del grupo intervenido. |

**Resultado ilustrativo del piloto** (tickets elegibles de bajo riesgo):

| Indicador | Antes | Durante el piloto |
| --- | ---: | ---: |
| Tickets pendientes | 25 | 16 |
| Tiempo mediano de validación | 24 h | 10 h |
| Tickets cerrados | 28 | 41 |
| Tickets reabiertos | 2 | 2 |

Estos valores **no son resultados de una operación real**. La reducción se representa únicamente para el grupo del piloto; no debe confundirse con las proyecciones generales de los escenarios.

### Agentes representados

- **Myko:** entrevista, orientación y conversación con el usuario.
- **Cordy (Ingeniería):** criterios técnicos y propuestas para el flujo.
- **Bolete (Operaciones):** coordinación del piloto, responsables y seguimiento.
- **Amanita (Seguridad):** revisión de permisos y controles obligatorios.

## 🧰 Tecnologías utilizadas

| Categoría | Tecnologías |
| --- | --- |
| Aplicación | React 19, TypeScript 5, TanStack Router / TanStack Start |
| Desarrollo y compilación | Vite 8, Node.js y gestor de paquetes npm o Bun |
| UI y estilos | Tailwind CSS 4, componentes Radix UI / shadcn, Lucide React |
| Visualizaciones | Componentes React y Recharts (dependencia disponible en el proyecto) |
| Pruebas | Vitest, Testing Library, jsdom |
| Plataforma de prototipado | Lovable |

## 🧭 Uso básico

### Recorrido A — Onboarding

1. Abrir `/`.
2. Completar la entrevista con Myko; las preguntas cambian según las prioridades seleccionadas.
3. Explorar la conexión simulada de herramientas y confirmar permisos de lectura.
4. Consultar el mapa de conocimiento y ejecutar el análisis inicial de demostración.
5. Abrir la Radiografía Inteligente, revisar sus hallazgos y explorar recomendaciones.

### Recorrido B — Tickets acumulados

1. Abrir `/casos/tickets`.
2. Enviar la pregunta sobre la acumulación de tickets.
3. Avanzar por investigación, diagnóstico y evidencias.
4. Comparar escenarios; la recomendación del prototipo es **validación por criticidad**.
5. Revisar y aprobar el piloto **en la interfaz simulada**.
6. Explorar ejecución, seguimiento y resolución parcial.

## 🔒 Seguridad, alcance y limitaciones

- **Fuentes e integraciones:** todos los registros y estados de conexión son ilustrativos. No hay acceso en vivo a Jira, Jenkins, GitHub, Slack ni Drive.
- **Permisos:** se simula su revisión. Las acciones con efectos reales requerirían autenticación, autorización y registro de auditoría.
- **IA y descubrimiento:** el comportamiento de Mycelium está guionado mediante datos y reglas del prototipo; no demuestra inferencia autónoma en un entorno productivo.
- **Simulaciones:** las cifras dependen de supuestos simplificados y no constituyen predicciones garantizadas.
- **Resolución:** el resultado presentado es una resolución **parcial y ficticia** de un piloto, no un cambio aplicado en una empresa real.
- **Privacidad:** no introducir datos empresariales sensibles ni credenciales reales en esta demostración..


## 🙌 Créditos

Prototipo preparado para la hackatón **«Comienza con tu segundo cerebro»**, con Mycelium como producto de referencia y **Andina Tech** como organización ficticia de demostración. Desarrollo y prototipado realizados en Lovable con apoyo de herramientas de IA.
