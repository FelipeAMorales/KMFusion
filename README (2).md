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

### Capturas

Las pantallas iniciales del onboarding están disponibles como recursos de imagen en `src/assets/onboarding/`. El resto de las interfaces relevantes se encuentra implementado como componentes React. Para mostrar capturas directamente dentro de GitHub, exportarlas a `docs/screenshots/` y después activar estas referencias:

```md
<!-- Al agregar las capturas al repositorio: -->
![Entrevista de Myko](docs/screenshots/entrevista-myko.png)
![Radiografía Inteligente](docs/screenshots/radiografia.png)
![Caso de uso: simulación](docs/screenshots/tickets-escenarios.png)
![Caso de uso: resultados](docs/screenshots/tickets-resultados.png)
```

No se incluyen enlaces a imágenes de `docs/screenshots/` hasta que esos archivos existan.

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

La entrevista **no pregunta al usuario qué descubrimiento le gustaría recibir para sorprenderse**. El hallazgo inesperado aparece después de la configuración y del análisis simulado de las fuentes autorizadas.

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

Stack confirmado a partir del `package.json` del proyecto:

| Categoría | Tecnologías |
| --- | --- |
| Aplicación | React 19, TypeScript 5, TanStack Router / TanStack Start |
| Desarrollo y compilación | Vite 8, Node.js y gestor de paquetes npm o Bun |
| UI y estilos | Tailwind CSS 4, componentes Radix UI / shadcn, Lucide React |
| Visualizaciones | Componentes React y Recharts (dependencia disponible en el proyecto) |
| Pruebas | Vitest, Testing Library, jsdom |
| Plataforma de prototipado | Lovable |

**No se necesita base de datos para la demostración actual**. El caso de uso funciona con datos y reglas locales predefinidos. El onboarding administra parte de su estado en el navegador.

## 🚀 Instalación y ejecución local

### Requisitos

- Git.
- Node.js en una versión compatible con las dependencias actuales del proyecto (se recomienda una versión LTS reciente).
- npm, incluido con Node.js.

### Pasos

```bash
# 1. Clonar el repositorio asociado al proyecto
# Sustituye la URL de ejemplo por la URL REAL del repositorio GitHub.
git clone <URL_REAL_DEL_REPOSITORIO>

# 2. Entrar a la carpeta descargada
cd <NOMBRE_DE_LA_CARPETA>

# 3. Instalar dependencias
npm install

# 4. Iniciar el servidor de desarrollo
npm run dev
```

Abrir la dirección local que indique Vite en la terminal (habitualmente `http://localhost:5173`).

> No se dispone aquí de la URL del repositorio GitHub; por eso **no se inventa una dirección de clonación**. Para ejecutar estos comandos, primero hay que conectar/exportar el proyecto de Lovable a un repositorio accesible.

### Variables de entorno

No se identificó ninguna variable obligatoria para ejecutar el recorrido **simulado** descrito. No debes añadir credenciales reales de Jira, Slack, GitHub u otros servicios: esta demostración no las necesita.

### Comandos disponibles

```bash
npm run dev       # Desarrollo local
npm run build     # Compilar para producción
npm run preview   # Previsualizar la compilación
npm run test      # Ejecutar las pruebas con Vitest
npm run lint      # Ejecutar ESLint
```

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

Para una demostración guiada, la interfaz del caso incluye un **modo demostración** para revisar etapas sin representar una aprobación real.

### Rutas relevantes

```text
/                  Onboarding y Radiografía Inteligente
/casos             Catálogo de casos de uso
/casos/tickets     Caso 1: acumulación de tickets (8 etapas)
```

El parámetro `?etapa=N` se utiliza para navegar entre etapas del caso de tickets; las acciones sensibles siguen las restricciones de la interfaz.

## 📁 Estructura principal del proyecto

```text
src/
├── assets/
│   ├── brand/                 # Recursos visuales de Mycelium y agentes
│   └── onboarding/            # Imágenes de referencia del onboarding
├── components/
│   ├── onboarding/            # Entrevista, permisos, conocimiento y hallazgos
│   └── casos/
│       ├── TicketsCase.tsx    # Navegación y estado del caso de tickets
│       ├── stages.tsx         # Ocho etapas del caso de uso
│       └── kit.tsx            # Componentes visuales reutilizables
├── lib/
│   ├── interview.ts          # Reglas de la entrevista adaptativa
│   └── tickets-case.ts       # Datos ficticios y funciones de escenarios
├── routes/
│   ├── index.tsx             # Ruta /
│   ├── casos.index.tsx       # Ruta /casos
│   └── casos.tickets.tsx     # Ruta /casos/tickets
└── test/                     # Pruebas del onboarding y del caso de uso
```

## 🔒 Seguridad, alcance y limitaciones

- **Fuentes e integraciones:** todos los registros y estados de conexión son ilustrativos. No hay acceso en vivo a Jira, Jenkins, GitHub, Slack ni Drive.
- **Permisos:** se simula su revisión. Las acciones con efectos reales requerirían autenticación, autorización y registro de auditoría.
- **IA y descubrimiento:** el comportamiento de Mycelium está guionado mediante datos y reglas del prototipo; no demuestra inferencia autónoma en un entorno productivo.
- **Simulaciones:** las cifras dependen de supuestos simplificados y no constituyen predicciones garantizadas.
- **Resolución:** el resultado presentado es una resolución **parcial y ficticia** de un piloto, no un cambio aplicado en una empresa real.
- **Privacidad:** no introducir datos empresariales sensibles ni credenciales reales en esta demostración.

## 🧪 Pruebas y calidad

El proyecto dispone de pruebas para las reglas de la entrevista, conexiones/permisos, análisis, navegación y caso de uso de tickets. Para ejecutarlas:

```bash
npm run test
npm run lint
npm run build
```

Estos comandos permiten validar el código en el entorno local; el README no presupone que todas las pruebas hayan sido ejecutadas en la máquina de quien lo instala.

## 🗺️ Próximos pasos

- Incorporar evidencias y capturas exportadas al repositorio.
- Mejorar la trazabilidad entre fuentes y hallazgos simulados.
- Incorporar los otros dos casos propuestos: **«¿En qué quedó lo del problema de autenticación que vimos la semana pasada?»** y **«¿Por qué tardamos tanto en pasar un cambio a producción?»**.
- Si el proyecto pasa de prototipo a producto: desarrollar conectores autenticados, controles de acceso, análisis con fuentes reales, auditoría y validación de recomendaciones.

## 🤝 Contribución

Este es un proyecto de hackatón. Las contribuciones pueden proponerse mediante *issues* y *pull requests* **si el equipo habilita un repositorio colaborativo**. Se recomienda describir el cambio, adjuntar evidencia visual cuando corresponda y ejecutar `npm run test`, `npm run lint` y `npm run build` antes de solicitar revisión.

## ⚖️ Licencia

**Pendiente de definir por el equipo.** No se ha verificado un archivo `LICENSE` ni una autorización para publicar este prototipo bajo MIT u otra licencia. Hasta que se establezca una licencia explícita, **no debe asumirse que el código tiene licencia de uso o redistribución abierta**. El equipo también debe respetar los derechos de marca y de los recursos visuales de Mycelium.

## 🙌 Créditos

Prototipo preparado para la hackatón **«Comienza con tu segundo cerebro»**, con Mycelium como producto de referencia y **Andina Tech** como organización ficticia de demostración. Desarrollo y prototipado realizados en Lovable con apoyo de herramientas de IA.
