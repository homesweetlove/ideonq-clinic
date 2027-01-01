<p align="center">
  <a href="./README.md">English</a> |
  <a href="./README.ko.md">한국어</a> |
  <a href="./README.ja.md">日本語</a> |
  <a href="./README.zh-CN.md">简体中文</a> |
  <strong>Español</strong> |
  <a href="./README.de.md">Deutsch</a> |
  <a href="./README.fr.md">Français</a>
</p>

# IDEONQ Clinic — Demo de UI para recepción, cola de espera y agenda de citas de clínica (Clinic Management UI Showcase)

Esta es una **demo web estática sin conexión** que muestra los flujos de recepción y cola de espera de una clínica, las agendas de citas y consultorios, las historias de muestra y las listas de comprobación operativas del personal. Es un **prototipo de UI de gestión clínica** en JavaScript vanilla sin dependencias, que mantiene cada interacción en la memoria del navegador y usa solo datos sintéticos.

<p>
  <a href="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml"><img src="https://github.com/homesweetlove/ideonq-clinic/actions/workflows/verify.yml/badge.svg" alt="Verify public showcase"></a>
  <a href="https://ideonq-clinic.vercel.app"><img src="https://img.shields.io/badge/demo-Vercel-000000?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D20-339933?logo=node.js&logoColor=white" alt="Node.js 20 or newer">
  <img src="https://img.shields.io/badge/JavaScript-vanilla%20ES%20modules-F7DF1E?logo=javascript&logoColor=black" alt="Vanilla JavaScript ES modules">
  <img src="https://img.shields.io/badge/dependencies-none-blue" alt="No external dependencies">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License"></a>
</p>

![ideonq-clinic demo](docs/demo.gif)

[**▶ Abrir la demo web interactiva**](https://ideonq-clinic.vercel.app)

> **Public demonstration only.** Every person, record, schedule, clinic, and event shown here is invented. This repository contains **no production backend, real health records, authentication system, database schema, credentials, or deployment configuration.**

IDEONQ Clinic Public Showcase es una demo web estática independiente que presenta la dirección de producto y los flujos de pantalla de IDEONQ Clinic. No es un proyecto que publique un sistema real de operación de un centro médico ni que use información de pacientes reales.

**[Abrir la demo web interactiva](https://ideonq-clinic.vercel.app)** — incluye un flujo guiado de cuatro pasos, un diseño adaptable y un panel de historia sintética.

- No hay llamadas a API, inicio de sesión, cookies, analítica, almacenamiento del navegador ni dependencias externas.
- Todos los pacientes, citas y nombres de clínica de muestra son explícitamente ficticios.
- Los cambios permanecen en memoria y se restablecen al actualizar la página.
- Cambiar de rol solo modifica la UI de demostración; no implementa autorización.
- El backend clínico privado, el historial del código fuente, las migraciones de base de datos, las credenciales y la configuración de operaciones **no están incluidos**.

### Features

- **Panel** — recuentos de recepción, espera, en consulta y completados, además del estado de los consultorios 1, 2 y 3
- **Recepción · cola de espera** — tableros de en espera / en consulta / completado. Busque por nombre del paciente, código de recepción o consultorio, y luego llame o complete la visita
- **Transiciones de estado** — `대기 중` (en espera) → `호출` (llamada) → `완료` (completado). Una recepción completada no se puede reabrir con esta acción de la demo
- **Añadir una recepción sintética** — añade a la cola de espera un paciente sintético con un código `DEMO-P-`
- **Citas · agenda de consultorios** — línea de tiempo de solo lectura. Muestra el estado de llegada y de reserva, y la asignación de consultorio. No crea citas reales
- **Historia de muestra** — abre un panel de detalle de historia de muestra de solo lectura desde la lista de visitas. No hay información personal, diagnósticos, recetas ni historiales clínicos reales
- **Lista de comprobación operativa** — al alternar cuatro elementos operativos sintéticos se actualiza el progreso
- **Demo guiada de cuatro pasos** — registrar una recepción sintética → llamar a un consultorio → abrir una historia de muestra → marcar como completada
- **Cambio de rol (simulación de UI)** — administrador, médico, personal de recepción. Solo cambian los menús visibles; no es una comprobación de autorización
- **Diseño adaptable** — diseño ajustado al tamaño de pantalla, menú móvil y panel de detalle

| Rol | Pantallas visibles |
| --- | --- |
| Administrador | Panel, recepción · espera, citas · agenda, trabajo clínico, comprobación operativa |
| Médico | Panel, citas · agenda, trabajo clínico |
| Personal de recepción | Panel, recepción · espera, citas · agenda, comprobación operativa |

Toda interacción ocurre solo en la memoria del navegador y se restablece al actualizar la página. El código de la demo no tiene solicitudes al servidor, cookies ni almacenamiento local, y las pruebas de alcance público bloquean `fetch`, `XMLHttpRequest`, `WebSocket`, URL externas, `localStorage` y `sessionStorage`. El cambio de rol es una **simulación de UI, no una implementación de autorización de seguridad**.

### Workflow

```mermaid
flowchart LR
    A[Registrar recepción sintética] --> B[En espera]
    B --> C[Llamada]
    C --> D[Revisar historia de muestra]
    D --> E[Completado]
```

```mermaid
flowchart TD
    A[Browser demo] --> B[UI views]
    B --> C[In-memory model]
    C --> D[Synthetic fixtures]
```

La demo guiada recorre el flujo de recepción anterior solo dentro del navegador. El diagrama de estructura siguiente describe únicamente esta vitrina pública; no es una topología de despliegue ni un backend privado.

### Quickstart

Node.js 20 o posterior. No se instalan paquetes externos.

```bash
npm run serve
```

Abra `http://127.0.0.1:4173` en un navegador. `tools/serve.mjs` sirve solo `demo/` y se vincula a `127.0.0.1:4173`. Para inspeccionar solo los archivos de la demo, también puede servir `demo/index.html` con un servidor web estático.

```bash
npm test
```

`node --test tests/*.test.mjs` comprueba los datos sintéticos, las transiciones de estado, la búsqueda, los menús por rol y los límites del alcance público. GitHub Actions `Verify public showcase` ejecuta `npm test` con Node.js 22 en pushes y pull requests.

### Tech Stack

| Área | Tecnología |
| --- | --- |
| UI | HTML, CSS, vanilla JavaScript ES modules |
| Estado | Datos sintéticos en la memoria del navegador (`demo/model.mjs`, `demo/sample-data.mjs`) |
| Iconos | SVG de Lucide incluidos en el repositorio (`demo/icons.mjs`) |
| Servidor local | Node.js `http` (`tools/serve.mjs`), sin paquetes externos |
| Pruebas | Ejecutor de pruebas integrado de Node.js |
| CI | GitHub Actions, Node.js 22 |
| Demo pública | [ideonq-clinic.vercel.app](https://ideonq-clinic.vercel.app) |

### Repository Structure

```text
.
├── .github/workflows/verify.yml   # npm test en push y pull request
├── demo/
│   ├── index.html                 # estructura del documento
│   ├── app.mjs                    # renderizado e interacción
│   ├── model.mjs                  # estado en memoria, filtros, cambios de estado
│   ├── sample-data.mjs            # datos ficticios
│   ├── icons.mjs                  # iconos SVG de Lucide autocontenidos
│   └── styles.css                 # diseño adaptable
├── docs/
│   ├── ARCHITECTURE.md
│   └── PUBLIC-SCOPE.md
├── tests/
│   ├── model.test.mjs
│   └── public-scope.test.mjs
├── tools/serve.mjs                # servidor estático de demo/ en 127.0.0.1:4173
├── package.json
├── LICENSE
├── SECURITY.md
└── THIRD_PARTY.md
```

### Alcance del proyecto

| Incluido | No incluido |
| --- | --- |
| UI independiente en HTML/CSS/JavaScript | Código fuente completo de la aplicación Flutter privada original |
| Datos sintéticos e interacción local | Implementaciones de autenticación, autorización y cifrado de información médica |
| Flujos de pantalla y documentación técnica | Servidor de API, PostgreSQL, migraciones |
| Pruebas automatizadas, archivos estáticos | Copia de seguridad y recuperación, infraestructura de operaciones, secretos |

Esta demo es una **versión abreviada destinada a explicar el flujo de trabajo y la interfaz del producto**. No debe usarse para redactar historiales clínicos reales, tratar información personal, operar un centro médico, demostrar un nivel de seguridad ni desplegar un servicio en producción.

Consulte el [alcance público](docs/PUBLIC-SCOPE.md) para los principios de separación pública/privada, y la [arquitectura](docs/ARCHITECTURE.md) para la estructura simplificada.
Los avisos de licencia de los iconos están en [THIRD_PARTY.md](THIRD_PARTY.md). La orientación de seguridad y privacidad está en [SECURITY.md](SECURITY.md).

Ejecute `npm run serve`, abra `http://127.0.0.1:4173` y ejecute `npm test` para la suite de pruebas local (Node.js 20+).

**No es un dispositivo médico, un sistema de historia clínica electrónica ni una solución clínica lista para producción.** No la use con datos de pacientes ni para decisiones clínicas.

### License

El código de **solo este repositorio de vitrina** está disponible bajo la [MIT License](LICENSE). El nombre IDEONQ y las marcas identificativas no se conceden como marcas comerciales. Esta licencia no cubre repositorios privados de IDEONQ independientes ni código de terceros.
