# Guía: publicar una versión nueva de Summy

Guía personal. Sigue los pasos **en orden**. Dura unos 10 minutos.

> No escribas aquí contraseñas ni la ruta de tu `.jks`. Si el repositorio es público, cualquiera puede leer este archivo.

---

## Resumen rápido

1. **Android Studio:** subir `versionCode` y `versionName`.
2. **Android Studio:** generar la APK firmada con el mismo `.jks`.
3. **Explorador de Windows:** renombrar la APK a `summy.apk`.
4. **GitHub:** crear un Release y adjuntar `summy.apk`.
5. **GitHub:** editar `version.json` (siempre **después** del Release).
6. **Comprobar** que el aviso sale en un móvil con la versión anterior.

---

## Paso 1: Subir el número de versión (Android Studio)

1. Abre `app/build.gradle.kts`.
2. Dentro de `defaultConfig { ... }` cambia estas dos líneas:

   ```kotlin
   versionCode = 3        // sube siempre +1 respecto a la anterior
   versionName = "1.2"    // el texto que verá la gente
   ```

3. Pulsa **Sync Now** (barra amarilla que aparece arriba).

**Regla:** el `versionCode` tiene que ser **siempre mayor** que el de la versión anterior. Si no, Android no ofrece la actualización.

---

## Paso 2: Generar la APK firmada (Android Studio)

1. Menú **Build > Generate Signed App Bundle / APK...**
2. Elige **APK** y pulsa **Next**.
3. En *Key store path* pulsa **Choose existing...** y selecciona **el mismo `.jks` de siempre**. Nunca crees uno nuevo.
4. Escribe las contraseñas y el alias (o marca *Remember passwords* para que las recuerde).
5. Pulsa **Next**, elige la variante **release**, marca **V1** y **V2** y pulsa **Create**.
6. Cuando termine, pulsa **locate** en el aviso de abajo a la derecha. Si no lo ves, el archivo suele estar en `app\release\app-release.apk` dentro del proyecto.

---

## Paso 3: Renombrar la APK

1. En el Explorador de Windows, cambia el nombre de `app-release.apk` a **`summy.apk`**.
2. Debe llamarse **exactamente así**, en minúsculas. Es lo que hace funcionar el enlace fijo de descarga.

---

## Paso 4: Crear el Release (GitHub)

1. Entra en tu repositorio `summy-releases`.
2. Pulsa **Releases** (columna derecha) y luego **Draft a new release**.
3. En *Choose a tag* escribe una etiqueta nueva, por ejemplo `v1.2`, y pulsa **Create new tag**.
4. Pon un título, por ejemplo `Summy 1.2`.
5. Arrastra el archivo **`summy.apk`** a la zona *Attach binaries*. Espera a que termine de subir.
6. Pulsa **Publish release**.

---

## Paso 5: Actualizar `version.json` (GitHub)

Hazlo **después** del Release. Si lo haces antes, la gente recibiría el aviso sin que la APK esté disponible.

1. En el repositorio, abre `version.json` y pulsa el icono del **lápiz** (Edit).
2. Cambia los valores para que coincidan con el Paso 1:

   ```json
   {
     "versionCode": 3,
     "versionName": "1.2",
     "minVersionCode": 1,
     "apkUrl": "https://github.com/TU_USUARIO/summy-releases/releases/latest/download/summy.apk",
     "notas": "Qué ha cambiado en esta versión."
   }
   ```

3. Pulsa **Commit changes** y confirma.

**Campos:**

| Campo | Qué es |
|---|---|
| `versionCode` | El mismo número que pusiste en `build.gradle.kts`. |
| `versionName` | El mismo texto que pusiste en `build.gradle.kts`. |
| `minVersionCode` | Déjalo en `1`. Súbelo al mismo número que `versionCode` solo si quieres **obligar** a actualizar (se quita el botón "Más tarde"). |
| `apkUrl` | No cambia nunca. |
| `notas` | Lo que sale en el aviso de la app. |

---

## Paso 6: Comprobar que funciona

1. Abre en el navegador del móvil (o del ordenador) el enlace de `apkUrl`. Debería empezar a descargarse la APK.
2. Abre Summy en un móvil que tenga la **versión anterior**. Puede tardar unos minutos en aparecer, porque GitHub tarda en mostrar el `version.json` nuevo.
3. Debe salir el aviso de nueva versión. Pulsa **Actualizar** e **Instalar**.

---

## Reglas de oro

- Usa **siempre el mismo `.jks`**. Si cambia, Android rechaza la actualización.
- Guarda **copia del `.jks` y de sus contraseñas** fuera del proyecto (nube, pendrive). Si lo pierdes, no podrás actualizar ninguna app ya instalada.
- Sube siempre el `versionCode`.
- La APK tiene que llamarse siempre `summy.apk`.
- Primero el **Release** y después el **`version.json`**.
- En los móviles que reciben las versiones de GitHub, **no instales con el botón Run** de Android Studio: esa copia se firma con otra clave y luego la actualización falla.
- Antes de repartir, quita de la carpeta del proyecto cualquier archivo con contraseñas (por ejemplo `keystore.properties`).

---

## Problemas frecuentes

| Problema | Solución |
|---|---|
| "App not installed as package conflicts with an existing package" | La versión instalada está firmada con otra clave (por ejemplo, instalada con *Run*). Desinstala Summy en ese móvil e instala la APK firmada con el `.jks`. |
| No sale el aviso de actualización | Revisa que `versionCode` en `version.json` sea **mayor** que el instalado. Espera unos minutos y vuelve a abrir la app. Comprueba que el móvil tiene conexión. |
| Pide permiso para instalar | Es normal la primera vez: activa **Permitir desde esta fuente** para Summy y vuelve a pulsar **Actualizar**. |
| La descarga termina pero no se abre el instalador | Toca la notificación de descarga del móvil. |
| El enlace de descarga da error 404 | La APK no se llama exactamente `summy.apk`, o el Release no está publicado (si está en borrador, no cuenta). |
| Falla la compilación `lintVitalAnalyzeRelease` | Comprueba que en `app/build.gradle.kts`, dentro de `android { }`, tienes `lint { checkReleaseBuilds = false; abortOnError = false }`. |
