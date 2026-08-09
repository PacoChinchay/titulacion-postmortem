---
title: "SENATI Titulación Procurement Runbook"
spec: RFC-0001-PDSD
version: 1.1.0
status: Stable
authors:
  - "@egresado-pdsd-s6"
last_updated: 2026-08-09
audience: "Egresados PDSD — Semestre 6"
license: WTFPL-ish
---

<div align="center">

# `senati-titulacion-runbook`

**Especificación operativa para el aprovisionamiento de documentos académicos con firma digital vía SINFO Alumnos / Banner V9**

![status](https://img.shields.io/badge/status-stable-brightgreen)
![version](https://img.shields.io/badge/version-1.1.0-blue)
![uptime](https://img.shields.io/badge/uptime-96.4%25-yellow)
![coverage](https://img.shields.io/badge/coverage-100%25%20happy%20path-success)
![deps](https://img.shields.io/badge/dependencies-1%20(tu%20plata)-critical)
![branch](https://img.shields.io/badge/branch-depo-orange)

</div>

---

> [!IMPORTANT]
> Si llegaste hasta aquí, felicitaciones: sabes abrir un `.md`. Eso ya te pone por encima del percentil 60 de la promoción. Sigue leyendo, que abajo está lo que realmente querías.

---

## Abstract

Este documento describe, de forma normativa y reproducible, el procedimiento *end-to-end* para el aprovisionamiento de documentos académicos oficiales (en adelante, **artefactos**) emitidos por SENATI con firma digital, para egresados del programa **Desarrollo de Software (PDSD)**.

El procedimiento se ejecuta íntegramente sobre el stack `SINFO Alumnos → Banner V9 (Ellucian, release 8.7.2) → Plataforma de Pagos`. No requiere presencialidad, no requiere trámite físico, y no requiere que le preguntes al grupo de WhatsApp cada 20 minutos.

**Tiempo estimado de ejecución del happy path:** ~10 minutos.
**Tiempo estimado del flujo de remediación:** variable, depende de Mesa de Ayuda.

---

## Tabla de contenidos

- [1. Scope y Non-Goals](#1-scope-y-non-goals)
- [2. Audiencia objetivo](#2-audiencia-objetivo)
- [3. Terminología y convenciones](#3-terminología-y-convenciones)
- [4. Arquitectura del sistema](#4-arquitectura-del-sistema)
- [5. Precondiciones](#5-precondiciones-preconditions)
- [6. Catálogo de artefactos y pricing](#6-catálogo-de-artefactos-y-pricing)
- [7. Procedimiento A — Happy Path](#7-procedimiento-a--happy-path)
- [8. Procedimiento B — Remediación de requisitos](#8-procedimiento-b--remediación-de-requisitos-fallback)
- [9. Catálogo de errores conocidos](#9-catálogo-de-errores-conocidos-troubleshooting)
- [10. SLA y post-condiciones](#10-sla-y-post-condiciones)
- [11. Procedimiento C — Descarga del artefacto (Email Link Roto)](#11-procedimiento-c--descarga-del-artefacto-email-link-roto)
- [12. FAQ](#12-faq)
- [13. Contributing](#13-contributing)
- [14. Changelog](#14-changelog)

---

## 1. Scope y Non-Goals

### 1.1 In scope

- Solicitud de **Constancia de Egresado** y **Certificado de Estudios** con firma digital.
- Generación, validación y liquidación del ticket de pago.
- Remediación de requisitos académicos incompletos (carga de documentos).

### 1.2 Out of scope (Non-Goals)

| Ítem | Estado | Nota |
|---|---|---|
| Título a Nombre de la Nación | ❌ Fuera de alcance | Es otro pipeline. Otro RFC, otro día. |
| Acreditación de nivel de inglés | ❌ Fuera de alcance | Ver *Centro de Idiomas*. Suerte. |
| Sustentación de PIM (2da vez) | ❌ Fuera de alcance | Si estás acá por eso, ánimo. |
| Convencer a tu jefe de que ya eres técnico | ❌ Fuera de alcance | *Not a technical problem.* |

---

## 2. Audiencia objetivo

Este runbook está dirigido a:

- **Primary persona:** Egresado PDSD-S6 que necesita su constancia y no quiere leer 40 capturas desordenadas en un chat grupal.
- **Secondary persona:** El mismo, pero a las 2 a.m., con el trámite a medias y el modal de error en pantalla.
- **Tertiary persona:** El que abrió esto en el bloc de notas de Windows y ahora ve puros asteriscos y numerales. Hermano, es Markdown. `Ctrl+Shift+V` en cualquier editor decente, o ábrelo en el navegador. Te dedicamos la sección [12. FAQ](#12-faq).

---

## 3. Terminología y convenciones

Las palabras clave **DEBE**, **NO DEBE**, **DEBERÍA**, **NO DEBERÍA** y **PUEDE** en este documento se interpretan conforme al [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119), porque somos gente seria.

| Término | Definición |
|---|---|
| **SINFO** | Sistema de Información académico. El *entry point* de todo. |
| **Banner V9** | ERP académico de Ellucian, release `8.7.2`. Interfaz legacy, comportamiento legacy, tolerancia a fallos legacy. |
| **Artefacto** | Documento académico oficial con firma digital. El *build output* de este pipeline. |
| **Ticket** | Identificador de la orden de pago. *Correlation ID* entre la solicitud y la pasarela. |
| **CFP** | Centro de Formación Profesional. En este runbook: `CFP LUIS CÁCERES GRAZIANI`. |
| **Incidencia** | *Support ticket*. El mecanismo de remediación cuando falla la validación de precondiciones. |
| **Happy path** | El flujo donde nada explota. Existe. Lo hemos visto. |

---

## 4. Arquitectura del sistema

```mermaid
flowchart TD
    A["Campus Virtual SENATI<br/>(auth layer)"] --> B["SINFO Alumnos"]
    B --> C["Banner V9 · Ellucian 8.7.2"]
    C --> D{"Menú de Servicio"}
    D -->|"Path A"| E["Iniciar trámite de documentos<br/>con firma digital"]
    D -->|"Path B"| F["Requisitos para la titulación"]
    D -->|"Path C"| X["Ver documentos académicos"]
    E --> G["Solicitud de servicio<br/>(form)"]
    G --> H["Detalle de solicitud<br/>(form)"]
    H --> I["Cola de documentos pendientes"]
    I --> J["Plataforma de Pagos<br/>(new tab)"]
    J --> K{"Yape / Tarjeta"}
    K --> L["Comprobante + email"]
    L --> M(["Artefacto en cola de emisión"])
    M -.->|"async, SLA undefined"| Q["📧 Email transaccional<br/>'... : Firmado'"]
    Q --> R{"Botón 'Clic Aquí'"}
    R -->|"🔴 BROKEN, ver §9.5"| X
    R -.->|"esperado (nunca observado)"| W(["PDF descargado"])
    X --> Y["Visualizar"]
    Y --> W
    F --> N{"Validación de requisitos"}
    N -->|"PASS"| E
    N -->|"FAIL"| O["solicitudes.senati.edu.pe<br/>Centro de Incidencias"]
    O --> P["Carga de documentos<br/>(PDF)"]
    P --> N
```

> [!NOTE]
> El sistema es **stateful y frágil**. Toda la navegación DEBE hacerse con los controles de la propia aplicación. Ver [§9.1](#91-err_session_invalidated).

---

## 5. Precondiciones (Preconditions)

Antes de ejecutar el Procedimiento A, el egresado **DEBE** satisfacer:

- [ ] Credenciales válidas del campus virtual (no expiradas).
- [ ] Estado académico: **EGRESADO** confirmado en el sistema.
- [ ] Requisitos académicos en estado `PASS` (ver [§8](#8-procedimiento-b--remediación-de-requisitos-fallback) si alguno está en `FAIL`).
- [ ] Un método de pago funcional: **Yape** o **tarjeta** (débito/crédito).
- [ ] Saldo suficiente. Este es el único *hard dependency* real del pipeline.
- [ ] Navegador con soporte para pestañas múltiples (o sea, cualquiera de este siglo).

> [!WARNING]
> **NO DEBES** ejecutar el Procedimiento A si no has validado tus requisitos previamente. El sistema te dejará solicitar y pagar igual, pero el artefacto quedará bloqueado en cola. Y el reembolso no está documentado en ningún lado.

---

## 6. Catálogo de artefactos y pricing

El dropdown `Servicio` expone el siguiente catálogo. Es el **único** campo del formulario que requiere una decisión real; el resto son *sane defaults*.

| Servicio | Costo | Relevancia | Nota |
|---|---:|:---:|---|
| `CONSTANCIA DE EGRESADO` | **S/ 50.00** | ⭐ **Alta** | El que el 95% de ustedes necesita. |
| `CERTIFICADO DE ESTUDIOS PT, TE, PR` | **S/ 60.00** | ⭐ Media | Solo si te lo piden explícitamente. |
| `CERTIFICACIÓN PARCIAL` | — | Baja | No aplica al caso de uso estándar. |
| `Constancia de Estudios PT, TE, PR, CT` | — | Baja | Distinto de *Constancia de Egresado*. Lee bien. |
| `CONSTANCIA DE NOTAS PT, TE, PR, CT` | S/ 40.00 | Baja | Usado como *dry run* en las capturas de este doc. |

> [!TIP]
> `Constancia de Estudios` ≠ `Constancia de Egresado`. Están a dos líneas de distancia en el mismo dropdown. Un `off-by-one` acá te cuesta 50 soles y no hay `git revert`.

---

## 7. Procedimiento A — Happy Path

### Step 0 · Autenticación e ingreso a SINFO

Inicia sesión en el campus virtual y localiza la tarjeta **`Sinfo Alumnos`**.

![SINFO Alumnos](assets/01-sinfo-alumnos-card.png)

---

### Step 1 · Navegar a `Menú de Servicio`

Ya dentro de Banner V9: pestaña **`Servicios al alumno`** → pestaña **`Menú de Servicio`**.

![Menú de Servicio](assets/03-menu-de-servicio-tab.png)

---

### Step 2 · Invocar el flujo de trámite

Se exponen cuatro endpoints. Selecciona **`Iniciar trámite de documentos con firma digital`**.

![Iniciar trámite](assets/04-iniciar-tramite.png)

| Endpoint | Propósito |
|---|---|
| `Requisitos para la titulación` | Validación de precondiciones → [§8](#8-procedimiento-b--remediación-de-requisitos-fallback) |
| `Iniciar trámite de documentos con firma digital` | **← este** |
| `Ver estatus` | Consulta de estado de solicitudes |
| `Ver documentos académicos` | Descarga de artefactos ya emitidos |

---

### Step 3 · Solicitud de servicio

Formulario con tres campos requeridos:

```yaml
categoria: "Documentos académicos"     # valor único
campus:    "CFP LUIS CÁCERES GRAZIANI" # valor único
servicio:  "CONSTANCIA DE EGRESADO"    # ⚠️ único campo con decisión real
```

![Solicitud de servicio](assets/05-solicitud-servicio-dropdown.png)

→ `Continuar`

---

### Step 4 · Detalle de solicitud

![Detalle de solicitud](assets/06-detalle-solicitud-servicio.png)

```yaml
numero_de_copias: 1
metodo_de_entrega: "CERTIFICADO EN LINEA"
total_de_monto: 50.00                   # auto-computed, read-only
programa_academico: "Desarrollo de Software"
ultimo_modulo: "DESARROLLO DE SOFTWARE - SEMESTRE 6 (HASTA PDSD-S6)"
comentarios: null                       # optional
```

→ `Guardar`

> [!CAUTION]
> `Guardar` **no** ejecuta el pago. Solo persiste la solicitud y la encola. El pago es un paso separado, aguas abajo.

---

### Step 5 · Liquidación del ticket (Payment Gateway)

Tras `Guardar`, el sistema redirige a la **cola de documentos pendientes**. Desde ahí:

1. Localiza el link de **pago** asociado a tu solicitud. Clic.
2. Se abre una **nueva pestaña** con la `Plataforma de Pagos`.
3. Selecciona la opción **`TICKET`**.
4. **Copia el código del ticket.** ⚠️ Verifica que **no arrastre espacios** al inicio o al final. El validador es estricto y el mensaje de error no es descriptivo. Un `.trim()` mental, pues.
5. → `Continuar`
6. Acepta los **términos y condiciones** (checkbox → aceptar).
7. → `Proceder con el pago`
8. Selecciona método: **Yape** o **Tarjeta**.
9. Completa los datos y confirma. La transacción liquida en un par de minutos.

**Expected output:**

![Comprobante de pago](assets/08-comprobante-pago.png)

En paralelo, recibirás un **email de confirmación**. Este es tu *proof of payment* — guárdalo.

Vuelve a la pestaña de Banner y usa el botón de **regresar de la propia página** (nunca el del navegador). La solicitud debe figurar ahora como **pagada**.

---

## 8. Procedimiento B — Remediación de requisitos (Fallback)

> Ejecutar **únicamente** si la validación de precondiciones retorna `FAIL` en algún requisito.

### Step B0 · Diagnóstico

`Menú de Servicio` → **`Requisitos para la titulación`**

![Requisitos para la titulación](assets/09-requisitos-titulacion.png)

Se renderiza la pantalla **Validación de Titulación**, con una tabla `Requisitos Académicos / Estado`. Ahí identificas exactamente qué te falta.

![Validación de titulación](assets/10-validacion-titulacion.png)

El sistema expone el link **`Formulario Atención Alumnos`** → apunta a `https://solicitudes.senati.edu.pe/`

---

### Step B1 · Abrir incidencia

En el **Historial de Incidencias** → botón **`Crear nueva Incidencia`**.

![Historial de incidencias](assets/11-historial-incidencias.png)

---

### Step B2 · Clasificar la incidencia

Categoría → **`TITULACIÓN ESTUDIANTES`**

![Categoría de consulta](assets/12a-categoria-consulta.png)

Tema → **`Subir Foto / Certificado Oficial de Estudios Secundaria para mi Título a Nombre de la Nación`**

![Tema de consulta](assets/12b-tema-consulta.png)

**Constraints del artefacto a cargar:**

| Constraint | Valor |
|---|---|
| Formato | `PDF` |
| Tamaño máximo (upload directo) | `2 MB` |
| Si excede 2 MB | Subir a hosting externo y pegar la URL |
| Requisito del certificado de secundaria | **DEBE** llevar la firma del Director de la I.E. emisora |

→ `Iniciar trámite`

![Iniciar trámite de incidencia](assets/12c-iniciar-tramite-incidencia.png)

---

### Step B3 · Registrar solicitud

![Detalle de solicitud de incidencia](assets/13-detalle-solicitud-incidencia.png)

```yaml
detalle_de_la_incidencia: "<descripción, max 500 chars>"
sede: "ZONAL LIMA-CALLAO / CFP LUIS CÁCERES GRAZIANI"
archivos_adjuntos: "<file.pdf>"   # o URL si > 2MB
```

→ `Registrar Solicitud`

La incidencia aparecerá en el Historial. Cuando pase a estado **`Atendido`**, vuelve al [Procedimiento A](#7-procedimiento-a--happy-path).

---

## 9. Catálogo de errores conocidos (Troubleshooting)

### 9.1 `ERR_SESSION_INVALIDATED`

![Modal de error](assets/07-error-sesion.png)

```
go.senati.edu.pe dice
Error occurred. Either services are down or your session is expired.
Try re-logging in. If issue continues contact your administrator.
```

| Campo | Valor |
|---|---|
| **Severidad** | 🔴 Bloqueante |
| **Reproducibilidad** | 100% |
| **Trigger** | Recargar la página (`F5` / `Ctrl+R`) **o** usar la flecha «atrás» del navegador dentro del flujo. |
| **Causa raíz** | La sesión de Banner es *stateful* y no tolera navegación fuera de sus propios controles. Rompes el estado, mueres. |
| **Recuperación** | No hay. El modal es un `alert()` sin salida útil. **Cierra la pestaña**, vuelve a SINFO Alumnos y reinicia el flujo desde el Step 1. |
| **Mitigación** | **NO DEBES** usar `F5` ni el botón «atrás» del navegador. Navega **exclusivamente** con los botones y breadcrumbs de la aplicación. |

> [!CAUTION]
> Este es el error que más tiempo te va a costar. No es tu internet. No es tu laptop. Es el diseño. Acéptalo y navega con los botones de la página.

---

### 9.2 `ERR_TICKET_CODE_INVALID`

| Campo | Valor |
|---|---|
| **Severidad** | 🟡 Media |
| **Síntoma** | El código de ticket es rechazado por la pasarela pese a estar «bien copiado». |
| **Causa raíz** | Whitespace residual (leading/trailing) al copiar el código. |
| **Fix** | Pega en un editor plano, elimina espacios, vuelve a copiar. Literalmente un `String.prototype.trim()` manual. |

---

### 9.3 `ERR_PRECONDITION_FAILED`

| Campo | Valor |
|---|---|
| **Severidad** | 🟠 Alta |
| **Síntoma** | El trámite no avanza o el artefacto queda bloqueado pese al pago. |
| **Causa raíz** | Requisitos académicos incompletos (documentos no cargados). |
| **Fix** | Ejecutar el [Procedimiento B](#8-procedimiento-b--remediación-de-requisitos-fallback). |

---

### 9.4 `ERR_WRONG_ARTIFACT_PURCHASED`

| Campo | Valor |
|---|---|
| **Severidad** | 💸 Crítica (financiera) |
| **Síntoma** | Pagaste `Constancia de Estudios` cuando querías `Constancia de Egresado`. |
| **Causa raíz** | Error humano en el dropdown. Clásico `off-by-one`. |
| **Fix** | Ninguno documentado. No hay rollback. No hay `git reset --hard`. Vuelve a pagar. |
| **Mitigación** | Lee el dropdown **dos veces** antes de dar `Continuar`. Es el único paso irreversible con costo. |

---

### 9.5 `ERR_EMAIL_LINK_DEAD`

![Email de notificación de firma](assets/14-email-notificacion-firmado.png)

| Campo | Valor |
|---|---|
| **Severidad** | 🟡 Media (cosmético — existe fallback funcional) |
| **Síntoma** | El botón `Clic Aquí` del email "Certificación Electrónica ... : Firmado" no descarga nada. No hay loader, no hay error 404, no hay nada. Silencio absoluto en devtools. |
| **Reproducibilidad** | Alta. Confirmado en producción, sin excepciones observadas. |
| **Causa raíz** | Desconocida. `NULL_POINTER` en algún template de email, token de firma expirado antes de ser consumido, o simplemente nadie testeó ese botón antes de mergear. No hay logs expuestos al usuario final para confirmar cuál. |
| **Recuperación** | Ejecutar el [Procedimiento C](#11-procedimiento-c--descarga-del-artefacto-email-link-roto): `SINFO Alumnos → Menú de Servicio → Ver documentos académicos → Visualizar`. |
| **Mitigación** | Ninguna del lado del usuario. El propio correo ya documenta el fallback en la letra chica — ve directo ahí y ahórrate el `Clic Aquí`. |

> [!TIP]
> No pierdas los 5 minutos que perdimos nosotros haciendo click repetido pensando que era un tema de caché del navegador. No lo es. Ve directo a [§11](#11-procedimiento-c--descarga-del-artefacto-email-link-roto).

---

## 10. SLA y post-condiciones

| Métrica | Valor |
|---|---|
| Tiempo de ejecución del happy path | ~10 min |
| Tiempo de liquidación del pago | ~2 min |
| **Tiempo de emisión del artefacto** | ⏳ **`undefined`** |

> [!NOTE]
> **El SLA de emisión no está documentado por el proveedor.** No sabemos cuánto demora. Nadie sabe. Una vez confirmado el pago, el contador arranca y toca esperar.
>
> Puedes monitorear el estado en `Menú de Servicio → Ver estatus`, y descargar el artefacto emitido desde `Ver documentos académicos`.
>
> Recibirás además un email de notificación cuando el artefacto quede `Firmado`. **Spoiler:** el botón de descarga de ese email no funciona. Ver [§11](#11-procedimiento-c--descarga-del-artefacto-email-link-roto) antes de darle click 15 veces pensando que es tu conexión.
>
> Si alguien mide el tiempo real, que abra un PR con el dato. Ver [§13](#13-contributing).

**Post-condiciones tras ejecución exitosa:**

- [x] Solicitud en estado `PAGADO`
- [x] Email de confirmación recibido
- [ ] Artefacto emitido con firma digital *(async, ver arriba)*

---

## 11. Procedimiento C — Descarga del artefacto (Email Link Roto)

> Ejecutar cuando el artefacto ya figura como emitido, llega el email de notificación **"Certificación Electrónica - [ARTEFACTO] : Firmado"**, y el botón embebido no hace absolutamente nada.

### Step C0 · Notificación y diagnóstico del bug

Al cerrar el ciclo async de firma (§10), SENATI dispara un correo transaccional:

![Email de notificación de firma](assets/14-email-notificacion-firmado.png)

El correo expone **dos** rutas de descarga. Solo una está implementada correctamente:

| Ruta | Mecanismo | Estado |
|---|---|---|
| Botón `Clic Aquí` | Redirect directo al PDF firmado | 🔴 `ERR_EMAIL_LINK_DEAD` — ver [§9.5](#95-err_email_link_dead) |
| "*También puede descargarlo ingresando a su SINFO...*" | Navegación manual dentro de Banner V9 | ✅ Funcional, 100% reproducible |

> [!WARNING]
> El botón `Clic Aquí` es, en la práctica, un `<a href>` con delirios de grandeza: no descarga nada, no redirige a nada, no lanza ningún error tampoco. Cero feedback, cero telemetría, cero excepción para hacer catch. El propio email ya te deja el fallback documentado en la letra chica del segundo párrafo — la mayoría no lo lee. Tú sí, porque estás leyendo este runbook.

### Step C1 · Re-entrar a SINFO Alumnos

Mismo *entry point* del [Step 0](#7-procedimiento-a--happy-path): campus virtual → tarjeta **`Sinfo Alumnos`**. Se abre en pestaña nueva — el correo roto no te ahorra este paso, así que tampoco pierdes nada haciéndolo de una.

![SINFO Alumnos](assets/01-sinfo-alumnos-card.png)

### Step C2 · `Menú de Servicio` → `Ver documentos académicos`

Ya dentro de Banner V9, en el mismo submenú del [Step 1](#7-procedimiento-a--happy-path) — pero esta vez el endpoint correcto **no** es `Iniciar trámite` (ese ya lo ejecutaste en §7), sino **`Ver documentos académicos`**.

![Ver documentos académicos](assets/15-ver-documentos-academicos.png)

### Step C3 · Visualizar y descargar

Se renderiza la tabla `Solicitudes de Servicio con Certificados`, una fila por artefacto solicitado. Verifica que la columna `Estado` diga **`Firmado`**; si dice cualquier otra cosa, el artefacto sigue en cola y no hay nada que descargar todavía (vuelve a [§10](#10-sla-y-post-condiciones) y sigue esperando el SLA `undefined`).

Clic en **`Visualizar`**, en la fila que corresponde a tu artefacto → el PDF se descarga directo. Sin redirect roto, sin drama.

![Lista de documentos firmados](assets/16-lista-documentos-firmados.png)

**Expected output:** un PDF con firma digital válida, en tu carpeta de descargas. `EOF`.

---

## 12. FAQ

<details>
<summary><b>¿Por qué me mandaste un archivo .md y no un PDF como una persona normal?</b></summary>
<br>

Porque somos egresados de **Desarrollo de Software**, no de gestión documental. Markdown es texto plano, versionable, diffeable y pesa 8 KB. Un PDF con las mismas capturas pesa 4 MB y no se puede hacer `git blame`.

Además: si estás leyendo esto renderizado, ya lo abriste bien. Enhorabuena.

</details>

<details>
<summary><b>Ya, pero ¿cómo se abre esto?</b></summary>
<br>

Cualquiera de estas:

- **GitHub / GitLab** → lo renderiza solo. Ya está. Esto es lo que estás haciendo ahora mismo si llegaste por el repo.
- **VS Code** → `Ctrl+Shift+V`
- **Obsidian / Typora / Notion** → arrastra y suelta
- **Bloc de notas** → funciona, pero vas a ver los asteriscos. Y vamos a saberlo.

</details>

<details>
<summary><b>¿Por qué el documento estaba en la rama `depo` y no en `main`?</b></summary>
<br>

*Character building.*

```bash
git fetch --all
git branch -r
git checkout depo
```

Si tuviste que buscar estos comandos, este documento ya cumplió dos propósitos.

</details>

<details>
<summary><b>¿Cuál pido: Constancia de Egresado o Certificado de Estudios?</b></summary>
<br>

**Constancia de Egresado** (S/ 50) salvo que te hayan pedido explícitamente el Certificado de Estudios (S/ 60). Ante la duda, pregunta a quien te lo está pidiendo, no al grupo.

</details>

<details>
<summary><b>Me salió el modal de error y perdí todo. ¿Qué hago?</b></summary>
<br>

[§9.1](#91-err_session_invalidated). Cierra la pestaña. Vuelve a empezar. Y esta vez no le des `F5`.

</details>

<details>
<summary><b>El email dice "Firmado" pero el botón "Clic Aquí" no descarga nada. ¿Está roto mi correo?</b></summary>
<br>

No, está roto el botón. Es un bug conocido, no tu instalación de Outlook ni tu navegador. Ve directo a [§11. Procedimiento C](#11-procedimiento-c--descarga-del-artefacto-email-link-roto) y descarga el artefacto por `SINFO → Menú de Servicio → Ver documentos académicos → Visualizar`. Dos minutos, sin drama.

</details>

<details>
<summary><b>¿Esto es una broma o es en serio?</b></summary>
<br>

`true`

</details>

---

## 13. Contributing

Los PRs son bienvenidos. Este documento es un *living document* y el sistema upstream cambia sin previo aviso ni changelog.

**Convención de commits:** [Conventional Commits](https://www.conventionalcommits.org/)

```bash
git checkout -b fix/sla-emision-documentado
git commit -m "docs: agregar tiempo real de emisión medido (N días hábiles)"
```

**Qué aporta más valor ahora mismo:**

- [ ] Capturas del flujo de pasarela (selección de ticket, T&C, Yape/tarjeta) — no documentadas por razones presupuestales.
- [ ] Tiempo real de emisión del artefacto (§10).
- [ ] Captura completa de la tabla `Requisitos Académicos`.
- [x] Confirmación de si el artefacto llega por email o solo por `Ver documentos académicos` — **ambos**, pero el link del email está roto ([§11](#11-procedimiento-c--descarga-del-artefacto-email-link-roto)).
- [ ] Reporte formal a Mesa de Ayuda del `ERR_EMAIL_LINK_DEAD` (§9.5) — nadie lo ha escalado todavía.

**Reportar un issue:** describe el error, el paso donde ocurrió y adjunta captura **con tus datos personales censurados**. No seas ese compañero.

---

## 14. Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/). Versionado [SemVer](https://semver.org/).

### `[1.1.0]` — 2026-08-09

#### Added
- Documentación del Procedimiento C — descarga del artefacto vía `Ver documentos académicos`, workaround al link roto del email de notificación.
- Nueva entrada en el catálogo de errores: `ERR_EMAIL_LINK_DEAD` (§9.5).
- Nodos de email transaccional y descarga en el diagrama de arquitectura (§4).
- Capturas: email de notificación, navegación a `Ver documentos académicos`, tabla de documentos firmados.

#### Fixed
- Renumeración de secciones 11–13 → 12–14 tras insertar el nuevo Procedimiento C.

### `[1.0.0]` — 2026-08-08

#### Added
- Documentación completa del Procedimiento A (happy path).
- Documentación del Procedimiento B (remediación de requisitos).
- Catálogo de artefactos con pricing.
- Catálogo de errores conocidos con causa raíz y mitigación.
- Diagrama de arquitectura del flujo.
- FAQ.

#### Known Issues
- SLA de emisión sin documentar (§10).
- Capturas de la pasarela de pago ausentes.
- `ERR_EMAIL_LINK_DEAD` sin escalar formalmente a Mesa de Ayuda (§9.5).

---

<div align="center">
<br>

**Fin del documento.**

Si llegaste hasta acá leyendo, ya sabes hacer tu trámite.
Si llegaste hasta acá scrolleando, vuelve a la [§7](#7-procedimiento-a--happy-path).

<sub>Todas las capturas fueron anonimizadas. Ningún dato personal fue herido durante la elaboración de este documento.</sub>

</div>
