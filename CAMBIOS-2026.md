# Cambios de la rama `update-2026`

> Esta rama es el mismo curso —los cursos de Unity 5—, preparada para abrirse con **Unity 6**. La rama
> principal sigue exactamente como en el vídeo.
> Revisado contra el código fuente de Unity 6 (octubre de 2026). **Comprobado en el editor, con Unity 6000.3.22f1 (diciembre de 2026), solo `Intro C#/U1 - Chuche`**: abre, compila y se juega. Los demás proyectos no se han comprobado en el editor. Si algo no abre o no compila, cuéntalo en la comunidad del curso.

## Cómo usarla

1. Instala **Unity 6** (la versión LTS que te ofrezca Unity Hub).
2. Descarga solo esta rama: `git clone --depth 1 -b update-2026 https://github.com/joanby/cursos-unity-5` (o, en GitHub, cambia a la
   rama `update-2026` y *Code → Download ZIP*). Sin el `--depth 1`, git se trae también el historial
   de la rama principal, con la caché antigua dentro.
3. En Unity Hub, **Add → Add project from disk** y elige la carpeta de un proyecto (`Intro C#/U1 - Chuche`, `Intro C#/U2 - Codigo Facilito`, `Unity 5 de Cero Experto/U2 - P1 - CoinsCollector`, `Unity 5 de Cero Experto/U2 - P2 - Space Wars`, `Unity 5 de Cero Experto/U2 - P3 - Dark Raider`, `Unity 5 de Cero Experto/U2 - P4 - IA`),
   no la raíz del repositorio.
4. Unity te avisará de que el proyecto es de una versión anterior: acepta la actualización.

## Qué ha cambiado y por qué

### La caché de Unity ya no está en el repositorio

La rama principal guarda en git la caché de Unity (`Library/`, `Logs/`, `obj/`…): **17448 de los 21696 ficheros**. Unity la regenera al abrir el proyecto y con Unity 6 se reconstruye
entera, así que solo hacía la descarga enorme. En esta rama no está, y el `.gitignore` evita que vuelva.
**No cambia nada de lo que ves en el vídeo:** escenas, scripts, modelos, materiales y ajustes siguen ahí.

### `Intro C#/U1 - Chuche`: la lista de paquetes, con la UI

El proyecto es de Unity 5 y no traía `Packages/manifest.json`. Al abrirlo, Unity 6 crea uno sin el paquete de la UI
(`com.unity.ugui`), y los dos scripts de la interfaz, `ViewInGame.cs` y `ViewGameOver.cs`, no compilan:

`error CS0234: The type or namespace name 'UI' does not exist in the namespace 'UnityEngine' (are you missing an assembly reference?)`

Ahora la carpeta trae su `Packages/manifest.json`, que es el que genera Unity 6000.3.22f1 más `"com.unity.ugui": "2.0.0"`.
Con él, el proyecto compila: el API Updater cambia `.velocity` por `.linearVelocity` en `PlayerController.cs` y
`MainScene` abre sin avisos. Al darle a Play, el botón Play empieza la partida, Chuche corre, recoge monedas y muere al caer.

### Scripts de utilidad que no compilan en Unity 6 y nadie usaba

Usan APIs que Unity ha eliminado (`GUIText`, `GUITexture`…). Ninguna escena, prefab ni script
del curso los usa, así que se han quitado para que el proyecto compile:

- `Intro C#/U2 - Codigo Facilito`: `ForcedReset.cs`, `SimpleActivatorMenu.cs`
- `Unity 5 de Cero Experto/U2 - P1 - CoinsCollector`: `ForcedReset.cs`, `SimpleActivatorMenu.cs`
- `Unity 5 de Cero Experto/U2 - P2 - Space Wars`: `ForcedReset.cs`, `SimpleActivatorMenu.cs`
- `Unity 5 de Cero Experto/U2 - P3 - Dark Raider`: `ForcedReset.cs`, `SimpleActivatorMenu.cs`
- `Unity 5 de Cero Experto/U2 - P4 - IA`: `ForcedReset.cs`, `SimpleActivatorMenu.cs`

### El código del curso no se ha tocado

Los scripts que escribimos en el vídeo están igual. Lo que puedes ver en la consola de Unity 6:

- `Intro C#/U1 - Chuche`: .velocity (en Rigidbody, hoy linearVelocity; lo cambia el API Updater)
- `Intro C#/U2 - Codigo Facilito`: .drag (hoy linearDamping; lo cambia el API Updater); .velocity (en Rigidbody, hoy linearVelocity; lo cambia el API Updater); FindObjectOfType (obsoleto: aviso amarillo); propiedades antiguas de ParticleSystem (obsoletas)
- `Unity 5 de Cero Experto/U2 - P1 - CoinsCollector`: .drag (hoy linearDamping; lo cambia el API Updater); .velocity (en Rigidbody, hoy linearVelocity; lo cambia el API Updater); Application.LoadLevel (obsoleto; hoy SceneManager); FindObjectOfType (obsoleto: aviso amarillo); atajos de Unity 4 (rigidbody., renderer.…): los reescribe el API Updater; propiedades antiguas de ParticleSystem (obsoletas)
- `Unity 5 de Cero Experto/U2 - P2 - Space Wars`: .drag (hoy linearDamping; lo cambia el API Updater); .velocity (en Rigidbody, hoy linearVelocity; lo cambia el API Updater); FindObjectOfType (obsoleto: aviso amarillo); propiedades antiguas de ParticleSystem (obsoletas)
- `Unity 5 de Cero Experto/U2 - P3 - Dark Raider`: .drag (hoy linearDamping; lo cambia el API Updater); .velocity (en Rigidbody, hoy linearVelocity; lo cambia el API Updater); Application.LoadLevel (obsoleto; hoy SceneManager); FindObjectOfType (obsoleto: aviso amarillo); atajos de Unity 4 (rigidbody., renderer.…): los reescribe el API Updater; propiedades antiguas de ParticleSystem (obsoletas)
- `Unity 5 de Cero Experto/U2 - P4 - IA`: .drag (hoy linearDamping; lo cambia el API Updater); .velocity (en Rigidbody, hoy linearVelocity; lo cambia el API Updater); FindObjectOfType (obsoleto: aviso amarillo); atajos de Unity 4 (rigidbody., renderer.…): los reescribe el API Updater; propiedades antiguas de ParticleSystem (obsoletas)

Son avisos (amarillos) o cambios que Unity hace solo al abrir el proyecto: el juego funciona igual.

## Lo que se ve distinto al vídeo

La interfaz del editor: Unity 6 ha movido y rediseñado paneles y menús. Lo que aprendes en el
curso (componentes, físicas, scripts, escenas) es exactamente lo mismo.
