# TGAppPro

Aplicación para Android, llamada ITEnglish en su última versión, para practicar inglés técnico de ingeniería de software con preguntas, pronunciación, escucha y ahorcado.

| Dato | Detalle |
|---|---|
| Trabajo de grado | Prototipo de aplicación móvil como apoyo en inglés técnico, enfocado a los estudiantes de último semestre de Ingeniería de Sistemas |
| Autor | Joan Sebastián Díaz Ocampo |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2021 |
| Repositorios del trabajo | [C17-TGAppPro](https://github.com/cardel-trabajos-de-grado/C17-TGAppPro): aplicación para Android |
| Repositorio original | [joanssebas/TGAppPro](https://github.com/joanssebas/TGAppPro) |

## De qué trata

El trabajo propone un prototipo de aplicación móvil que apoye en inglés técnico a los estudiantes de último semestre de Ingeniería de Sistemas. La aplicación reúne términos de ingeniería de software en categorías y los trabaja con ejercicios cortos.

## Ramas

| Rama | Contenido |
|---|---|
| `master` | Versión más completa, 1.1, con cambios hasta el 9 de julio de 2021 |
| `main` | Rama por defecto, con una versión inicial de marzo de 2021 |

La descripción que sigue corresponde a `master`. En `main` solo funcionan el registro, el ingreso y la lista de categorías.

## Cómo funciona

La persona crea una cuenta con nombre, correo y contraseña, y puede recuperar la contraseña por correo. Una barra inferior lleva a las cinco secciones:

| Sección | Contenido |
|---|---|
| Practice | Categorías de práctica, además de pronunciación, escucha y ahorcado |
| Quiz | Categorías de evaluación y los mismos tres ejercicios |
| Rank | Usuarios ordenados por monedas |
| Wallet | Monedas acumuladas |
| Profile | Nombre, correo y cierre de sesión |

**Preguntas.** Son de selección entre cuatro opciones, con 30 segundos para cada una y cinco vidas. Al tocar el enunciado, la aplicación lo lee en inglés. Quien pierde las cinco vidas sale del ejercicio.

**Recorrido de una categoría.** Las preguntas llevan a un ejercicio de pronunciación y este a un ahorcado con las palabras de la categoría. Al final se muestran los aciertos y se suman 10 monedas por cada respuesta correcta.

**Pronunciación.** La aplicación muestra una frase y el reconocimiento de voz comprueba si la persona dijo el mismo texto.

**Escucha.** Se reproduce un audio y se responde una pregunta de cuatro opciones.

**Ahorcado.** Hay que adivinar un término a partir de su significado, con cinco intentos fallidos como límite.

Las preguntas y las categorías se leen de Firestore, en las colecciones `categories`, `categoriesP` y `listen`. Los términos del ahorcado y las frases de pronunciación están en el código.

## Tecnologías

- Java y Android, con versión mínima de SDK 16 y objetivo 30
- Firebase Authentication, Cloud Firestore y Firebase Storage para los audios
- Síntesis y reconocimiento de voz de Android
- Glide, CircleImageView y SmoothBottomBar para la interfaz

## Estructura del repositorio

| Ruta en `master` | Contenido |
|---|---|
| `app/src/main/java/com/moha/tgapp/` | Actividades, fragmentos y modelos |
| `app/src/main/res/` | Diseños, imágenes y sonidos |
| `app/build.gradle` | Dependencias y versiones de SDK |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar.

1. Clonar el repositorio y pasar a la versión completa con `git switch master`.
2. Crear un proyecto de Firebase con autenticación por correo y Firestore, y reemplazar `app/google-services.json`.
3. Cargar las categorías en `categories` y `categoriesP`, cada una con una subcolección `questions`, y las preguntas de escucha en `listen`.
4. Abrir la carpeta en Android Studio, sincronizar Gradle y ejecutar la aplicación.

La pronunciación necesita un dispositivo con reconocimiento de voz.

## Limitaciones

- Las preguntas no están en el repositorio, solo en la base de datos del autor.
- Las direcciones de los audios están escritas en el código. No se comprobó si siguen activas.
- El ejercicio de pronunciación exige que el texto reconocido sea idéntico a la frase.
- Las únicas pruebas son las de ejemplo que crea Android Studio.

## Licencia

El repositorio no declara licencia.
