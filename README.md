# Proyecto Integrador — Unidad I
--------------------
# Escenario Procedural con Animación de Cámara en Blender
# 1. Descripción general del proyecto

Este proyecto consiste en la generación automática de un escenario tridimensional mediante programación (modelado procedural) y la animación de una cámara que recorre dicho escenario siguiendo una trayectoria curva.

El objetivo principal es aplicar los conceptos fundamentales de graficación por computadora vistos en la unidad, incluyendo:

- Representación geométrica

- Modelado procedural

- Trayectorias mediante curvas

- Animación y control de cámara

- Iluminación y materiales

El desarrollo se realizó utilizando el software de código abierto Blender Foundation mediante su API en Python.

# 2. Objetivos
Objetivo general

Diseñar un entorno 3D generado por código en el que una cámara recorra un camino definido matemáticamente, demostrando el uso de geometría, animación y control de escena.

Objetivos específicos

- Generar un pasillo 3D de forma procedural

- Implementar un tramo recto y uno curvo

- Aplicar materiales y luces a la escena

- Crear una trayectoria mediante una curva

- Animar la cámara para que recorra el camino

- Lograr un movimiento suave y continuo

# 3. Descripción del funcionamiento

El proyecto se compone de cuatro sistemas principales:

3.1 Generación del escenario procedural

Se construye un pasillo mediante la creación repetitiva de cubos posicionados con ciclos (loops).

El escenario incluye:

- Paredes laterales

- Variación de materiales

- Tramo recto

- Tramo curvo generado con funciones trigonométricas

Esto demuestra cómo la programación puede automatizar la creación de geometría compleja.

3.2 Sistema de materiales e iluminación

Se crean materiales con el nodo Principled BSDF, modificando:

- Color base

- Rugosidad

- Emisión (para detalles)

La iluminación se realiza con una luz tipo Sun, simulando iluminación global uniforme.

3.3 Trayectoria de la cámara

El movimiento se controla mediante una curva 3D que funciona como guía.

La trayectoria está compuesta por:

- Segmento recto inicial

- Arco de circunferencia de 90°

La curva se genera matemáticamente utilizando seno y coseno para calcular cada punto del recorrido.

3.4 Sistema de animación

La animación utiliza dos restricciones principales:

- Follow Path → mueve la cámara sobre la curva

- Track To → orienta la cámara hacia un objetivo

Un objeto auxiliar (target) se desplaza ligeramente adelantado en la trayectoria, permitiendo que la cámara siempre mire hacia adelante y genere un movimiento cinematográfico suave.

La animación se define entre los frames 1 y 200 mediante keyframes del parámetro offset_factor.

# 4. Conceptos de graficación aplicados

Este proyecto integra múltiples fundamentos de la unidad:

- Geometría analítica → posicionamiento en el espacio 3D

- Álgebra lineal → transformaciones de objetos

- Curvas paramétricas → definición del recorrido

- Modelos de color → materiales RGB

- Representación de polígonos → mallas de cubos

- Animación → interpolación temporal

# 5. Resultados obtenidos

El resultado final es una escena tridimensional en la que:

- Se observa un pasillo generado automáticamente

- La cámara recorre el entorno de manera fluida

- Se percibe profundidad y cambio de dirección

- La iluminación permite distinguir volumen y materiales

Esto demuestra la correcta integración de programación y graficación 3D.

# Imagen visual
<img width="1782" height="939" alt="image" src="https://github.com/user-attachments/assets/dfc600dd-133c-4911-b606-dcfdb8f7d79c" />


# 7. Conclusión

El proyecto evidencia cómo la graficación por computadora combina matemáticas, programación y diseño visual para crear entornos tridimensionales dinámicos.

La animación de la cámara a lo largo de una trayectoria demuestra el uso práctico de curvas paramétricas y restricciones, mientras que la generación procedural resalta la eficiencia del modelado automatizado.

Este trabajo permite comprender de forma aplicada los fundamentos de la unidad y su relevancia en áreas como simulación, videojuegos y visualización digital.
