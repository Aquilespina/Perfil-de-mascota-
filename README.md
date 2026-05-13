# Perfil de Mascota 🐾

Esta es una aplicación básica de Android creada con **Jetpack Compose** para mostrar el perfil de una mascota.

## ¿Qué hace la aplicación?
Muestra una pantalla con:
*   Una imagen de fondo de una mascota.
*   El nombre de la mascota en letras grandes.
*   Una breve descripción sobre la mascota.

## Conceptos utilizados
Para construir esta app usamos herramientas sencillas de Compose:
*   **Box**: Para poner la imagen al fondo y el texto encima.
*   **Column**: Para organizar el nombre y la descripción uno debajo del otro.
*   **Text e Image**: Para mostrar las palabras y la foto.
*   **Modifier**: Para ajustar el tamaño y el espacio (padding).

## ¿Cómo personalizarla?

Si quieres cambiar la mascota:

1.  **Cambiar la foto**:
    *   Busca una imagen en tu computadora.
    *   Cámbiale el nombre a `mascota` (asegúrate de que sea .jpg o .png).
    *   Cópiala en la carpeta: `app/src/main/res/drawable/`.

2.  **Cambiar el nombre o la descripción**:
    *   Abre el archivo: `app/src/main/res/values/strings.xml`.
    *   Edita los textos dentro de `<string name="pet_name">` y `<string name="pet_description">`.

## Requisitos
*   Android Studio instalado.
*   Conocimientos básicos de Kotlin.
