# SIREJ Móvil (`SirejApp-tarea`)

Proyecto desarrollado en **Kotlin Multiplatform (KMP)** y **Compose Multiplatform** orientado a la gestión de expedientes judiciales, integrando la propiedad obligatoria `assignedJudge` (Juez / Jueza asignado) de extremo a extremo sobre la arquitectura compartida y la persistencia local con **SQLDelight / SQLite**.

---

## Integrantes del Equipo

* ING. CARMINIA MARCELA BARRIENTOS VIA
* ING. VÍCTOR RODRIGO GRÁJEDA PÉREZ
* ING. SAUL ARIEL ORELLANA PARRA
* ING. JORGE CARLOS PABÓN SUELDO
* ING. MIGUEL ÁNGEL RAMIREZ CAMACHO

---

## Opción Elegida y Alcance del Trabajo

* **Opción implementada:** Integración completa del campo **`assignedJudge: String`** (Juez o Jueza asignado al caso) en toda la arquitectura del proyecto `SirejApp-tarea`, con validación obligatoria (sin permitir valores vacíos ni solo espacios en blanco), visualización en tarjetas y formularios, búsqueda y filtrado por juez/a asignado, y persistencia local en base de datos SQLite.
* **Sustentación y entrega:** El código fuente funcional está disponible en este repositorio y se complementa con el video de sustentación grupal (5 a 8 minutos) donde todos los integrantes explican las modificaciones y muestran la aplicación en ejecución en el emulador.

---

## Modificaciones Realizadas por Capa Arquitectónica

Se actualizó el flujo de datos y presentación en las siguientes capas y archivos del proyecto:

* **Base de Datos y Persistencia (`SirejDatabase.sq` / `JudicialCaseEntity`):**
  * Incorporación de la columna `assigned_judge TEXT NOT NULL` en la tabla de casos judiciales.
  * Actualización de consultas (`selectAllCases`, `selectCaseById`, `insertCase`, `updateCase`) y registros semilla iniciales (`CASE-101` a `CASE-105`).
* **Modelo de Dominio (`JudicialCase.kt`):**
  * Inclusión de la propiedad `val assignedJudge: String` en la entidad de dominio `JudicialCase`.
* **Repositorios (`SqlDelightCaseRepository.kt`, `InMemoryCaseRepository.kt`):**
  * Mapeo de `assignedJudge` entre `JudicialCaseEntity` y `JudicialCase` para garantizar lectura, escritura y actualización persistente en SQLite, manteniendo consistencia en el repositorio en memoria.
* **Estado y ViewModels (`CaseFormUiState.kt`, `CaseFormViewModel.kt` y lógica de filtrado del listado):**
  * Incorporación de `assignedJudge` y `assignedJudgeError` en `CaseFormUiState`.
  * Manejo de cambios (`onAssignedJudgeChange`), precarga del valor al editar un expediente y validación obligatoria con mensajes de error personalizados si el campo está vacío o contiene solo espacios.
  * Ampliación del filtro de búsqueda para coincidir también con el juez o jueza asignado (`assignedJudge`).
* **Interfaz de Usuario (`CaseFormScreen.kt`, `CaseCard.kt`):**
  * Campo obligatorio **«Juez / Jueza asignado»** en `CaseFormScreen` con retroalimentación visual del error de validación.
  * Visualización de `Juez/a: <assignedJudge>` en `CaseCard` dentro del listado de expedientes.

---

## Estructura del Proyecto Kotlin Multiplatform

Este proyecto es una aplicación **Kotlin Multiplatform** dirigida a **Android** e **iOS**:

* `/iosApp`: contiene la aplicación iOS. Incluso cuando se comparte la interfaz con Compose Multiplatform, este directorio es el punto de entrada para la app de iOS y donde se agrega código SwiftUI si el proyecto lo requiere.
* `/shared`: contiene el código compartido entre las aplicaciones Compose Multiplatform y se divide en subcarpetas por plataforma:
  * `commonMain`: código común para todos los destinos (*targets*).
  * Otras carpetas específicas de plataforma (por ejemplo, `iosMain` para llamadas nativas como `CoreCrypto` en iOS, o `jvmMain` si se trabaja con un destino JVM/Desktop): código compilado únicamente para la plataforma indicada en el nombre de la carpeta.

---

## Ejecución de las Aplicaciones

Puedes utilizar las configuraciones de ejecución disponibles en la barra de herramientas de tu IDE o ejecutar directamente los siguientes comandos:

* **Aplicación Android:**
  ```bash
  ./gradlew :androidApp:assembleDebug