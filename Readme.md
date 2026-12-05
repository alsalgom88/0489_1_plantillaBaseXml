# 📱 Plantilla Base Android XML (ViewBinding)

Proyecto base de Android creado con **Android Studio**, usando **interfaz XML tradicional (Views)** y **ViewBinding**.  
Incluye varios ejemplos de layouts para trabajar distintos tipos de diseño.

---

## 🧩 Información del proyecto

- **Nombre:** plantillaBaseXml
- **Lenguaje:** Kotlin
- **UI:** XML (Views)
- **IDE:** Android Studio
- **SDK mínimo:** API 21+
- **Binding:** ViewBinding activado
- **Arquitectura:** Activity + XML

---

## 📂 Estructura del proyecto

```text
app/
 ├─ manifests/
 │   └─ AndroidManifest.xml
 │
 ├─ kotlin-java/
 │   └─ com.example.plantillabasexml/
 │       ├─ MainConstraintActivity.kt
 │       ├─ MainLinearActivity.kt
 │       └─ MainLegacyActivity.kt
 │
 ├─ res/
 │   ├─ layout/
 │   │   ├─ activity_main_constraint.xml
 │   │   ├─ activity_main_linear.xml
 │   │   └─ activity_main_legacy.xml
 │   │
 │   ├─ values/
 │   │   ├─ colors.xml
 │   │   ├─ strings.xml
 │   │   └─ themes.xml
 │   │
 │   ├─ mipmap/
 │   └─ xml/
 │       ├─ backup_rules.xml
 │       └─ data_extraction_rules.xml
 │
 └─ Gradle Scripts/
````

---

## 🧭 Activities incluidas

### 🔹 MainConstraintActivity

* Utiliza **ConstraintLayout**
* ViewBinding activado
* Ejemplo de:

  * Texto dinámico
  * Botón con `setOnClickListener`
  * Layout moderno y adaptable

### 🔹 MainLinearActivity

* Ejemplo con **LinearLayout**
* Útil para comprender layouts verticales y horizontales

### 🔹 MainLegacyActivity

* Ejemplo de layout más tradicional
* Pensado para comparar con enfoques actuales

---

## ⚙️ Tecnologías usadas

* Kotlin
* XML Layouts
* ViewBinding
* AppCompat
* Gradle Kotlin DSL (`.kts`)

---

## ▶️ Ejecución del proyecto

1. Abrir el proyecto en **Android Studio**
2. Esperar a la sincronización de Gradle
3. Seleccionar emulador o dispositivo físico
4. Ejecutar con **Run ▶**

---

## 🧪 Uso educativo

Proyecto diseñado como **plantilla base** para:

* DAM / DAW
* Aprender layouts XML
* Entender ViewBinding
* Comparar distintos tipos de layouts
* Practicar eventos y UI básica

---

## 🚀 Posibles ampliaciones

* Navegación entre Activities
* Fragmentos
* RecyclerView
* Room / APIs REST
* Material Design
* Migración a Jetpack Compose (comparativa)

---

## 🧑‍💻 Autor

* **Autor:** *Alejandro*
* **Curso:** DAM / DAW
* **Módulo:** Programació multimèdia / Android
* **Centro:** *El puig Castellar*

---

## 📄 Licencia

Proyecto de uso educativo.
Libre para modificar y reutilizar con fines formativos.

---

## Posada en marxa

| Component | Versió configurada |
|---|---|
| Android SDK (target) | 36 |
| Android SDK mínim | 21 |
| Kotlin | 2.0.21 |
| Android Gradle Plugin | 8.13.2 |
| Gradle Wrapper | 8.13 |

1. Clona el repositori amb `git clone https://github.com/alsalgom88/0489_1_plantillaBaseXml.git`.
2. Obre la carpeta del projecte amb Android Studio.
3. Instal·la l’SDK indicat i sincronitza el projecte amb Gradle. Utilitza un JDK compatible amb l’Android Gradle Plugin.
4. Selecciona un emulador o dispositiu compatible i executa la configuració `app`.

Per comprovar la compilació des del directori arrel:

```bash
./gradlew assembleDebug
./gradlew testDebugUnitTest
```

A Windows, substitueix `./gradlew` per `gradlew.bat`. Les versions provenen dels fitxers de configuració del repositori; la compilació s’ha de verificar localment.

## Estructura i bones pràctiques

- `app/src/main/`: codi i recursos de l’aplicació.
- `app/build.gradle.kts`: configuració del mòdul Android.
- `gradle/libs.versions.toml`: catàleg de dependències.
- No pugis credencials, claus de signatura ni configuracions locals amb dades personals.

## Recursos relacionats

Consulta la [col·lecció de projectes del mòdul 0489](https://github.com/alsalgom88?tab=repositories&q=0489) i la [documentació oficial d’Android](https://developer.android.com/).
