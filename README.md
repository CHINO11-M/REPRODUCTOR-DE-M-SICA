# 🎵 Reproductor de Música - C# Windows Forms

Proyecto académico desarrollado en C# utilizando la plataforma Windows Forms. El objetivo principal es diseñar un reproductor de audio de escritorio con una identidad visual propia, limpia y profesional, aplicando conceptos fundamentales de la Programación Orientada a Objetos (POO) como la **Abstracción** y el **Encapsulamiento**.

## 🧠 Enfoque Teórico Aplicado (Abstracción)
Siguiendo las pautas de la materia, el proyecto implementa la abstracción para ocultar la complejidad interna del manejo de archivos multimedia:
* **Simplificación:** Se aíslan los procesos técnicos de decodificación y reproducción de audio.
* **Organización:** La interfaz gráfica (UI) no maneja lógica compleja; solo interactúa con un "Motor de Audio" interno que expone funciones esenciales (`Reproducir`, `Pausar`, `Detener`).

## 🚀 Requisitos Funcionales y Visuales Cumplidos
* **Gestión de Archivos:** Apertura y carga de una o varias canciones en formato `.mp3` o `.wav` a una lista de reproducción visible.
* **Control Multimedia Completo:** Botones interactivos para Reproducir, Pausar, Detener, Siguiente y Anterior con iconos personalizados.
* **Sin Controles Muertos:** Cada botón tiene una función asignada o se deshabilita automáticamente si no puede usarse (por ejemplo, botón 'Siguiente' deshabilitado si es la última canción).
* **Control de Volumen y Progreso:** Barra de volumen funcional y barra de progreso que avanza dinámicamente con la canción.
* **Identidad Visual:** Diseño limpio, alineado y con una paleta de colores coherente (inspirada en interfaces modernas como Spotify).
* **Rutas Relativas:** No se utilizan rutas absolutas (`C:\Usuario\...`); todos los recursos y canciones se gesticulan de forma dinámica desde el directorio de la aplicación.
* **Manejo de Eventos de Teclado:** Captura de eventos a nivel de formulario para controlar la reproducción (Barra espaciadora para Play/Pause y flechas de dirección para cambiar de pista).

## 🛠️ Tecnologías y Herramientas
* **Lenguaje:** C# (.NET)
* **Interfaz:** Windows Forms (Diseñado desde el editor visual)
* **Control de Versiones:** Git y GitHub

## 👥 Integrantes
* David
* Wilmer

## 💻 Instrucciones de Instalación y Uso
1. Clonar este repositorio en tu equipo local.
2. Abrir el archivo de solución `.sln` en **Visual Studio**.
3. Asegurarse de que los recursos visuales (iconos) estén correctamente vinculados en la carpeta del proyecto.
4. Presionar `F5` o el botón **Iniciar** en Visual Studio para compilar y ejecutar el reproductor.
