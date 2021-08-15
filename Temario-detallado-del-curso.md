# Temario del curso #

1. INTRODUCCIÓN Y PREPARACIÓN

   1. Instalación de Arduino IDE
   2. Conocimiento básico del entorno de desarrollo
      * Conocimiento de botones de compilación y verificación de código
      * Editor de código
      * Monitor Serial
      * Consola de salida
   3. Conexión de la placa a la computadora
      * Instalación de driver USB
      * Comprobación de la comunicación con la placa Arduino
   4. Conocimiento general de una placa Arduino Uno o compatible
      * Puertos de entrada / salida digital
      * Puertos analógicos
      * Bloque de terminales de alimentación 
      * Conector USB
      * Conector de alimentación externa
   5. Ecosistema de módulos Grove

2. ESTRUCTURA BÁSICA DE UN PROGRAMA EN ARDUINO
   1. Introducción al concepto de funciones
       * Concepto de [caja negra en programación](https://es.wikipedia.org/wiki/Caja_negra_(sistemas))
       * Declaración y definición de funciones
       * Llamada a funciones
       * Argumentos de las funciones
   2. Variables
      * Tipos de datos char, int y float
      * Declaración de variables
      * Uso de variables
   3. Las funciones loop y setup en un programa de Arduino

3. SALIDAS DIGITALES
   1. Configuración de pines como entradas / salidas
      * Función pinMode()
      * Parámetros de la función pinMode()
      * Constante OUTPUT - Configuración de pines como salidas
   2. Escribiendo los pines de salida
      * Función digitalWrite()
      * Función delay()
   3. Conexión de un LED a la placa Arduino
   4. **PRACTICA1: Parpadeo**
      * Explicación del código
      * Carga del primer programa
      * Modificaciones y variaciones del programa básico
   5. **PRACTICA2: Semáforo**
      * Con lo aprendido hasta ahora pedir que el alumno desarrolle una secuencia de luces de semáforo
      * Explicación del código
   6. **PRACTICA3: Secuencia**
      * Permitir que el estudiante agregue más LEDs a su proyecto y realice una secuencia de luces a su gusto
      * Explicación del código

4. ENTRADAS DIGITALES
   1. Configuración de pines como entradas / salidas
      * Función pinMode()
      * Parámetros de la función pinMode()
      * Constantes INPUT e INPUT_PULLUP - Configuración de pines como entradas
   2. Leyendo pines de entrada
      * Función digitalRead()
   3. Conexión de un botón a la placa Arduino
   4. **PRACTICA 4: Control de LED con botón**
   5. **PRACTICA 5: Control de LED con dos botones**

5. PUERTO SERIE
   1. Conceptos básicos de la comunicación serial
   2. Transmisión de información desde Arduino a PC
      1. Función Serial.begin()
      2. Funciones Serial.print() y Serial.println()
    




