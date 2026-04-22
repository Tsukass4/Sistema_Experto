# Arquitectura de un Sistema Experto

Este documento describe los componentes principales de un sistema experto basados en la arquitectura mostrada en la imagen.

---

## 1. Módulo de Adquisición de Conocimiento

### ¿Qué es?
Es el componente que obtiene conocimiento desde expertos, sistemas cognitivos, sensores o bases de datos.

### ¿Para qué sirve?
Para alimentar al sistema experto con información relevante y actualizada.

### ¿Cómo funciona?
Recopila información, la analiza y la transforma en una estructura que el sistema pueda utilizar.

### Ejemplo
Un sistema médico recibe información de doctores y registros clínicos para generar reglas de diagnóstico.

---

## 2. Base de Conocimiento

### ¿Qué es?
Es el repositorio donde se almacena el conocimiento en forma de reglas y relaciones.

### ¿Para qué sirve?
Para proporcionar la información necesaria al sistema para tomar decisiones.

### ¿Cómo funciona?
Organiza el conocimiento mediante reglas lógicas como "si-entonces".

### Ejemplo
"Si temperatura > 38°C y hay tos → posible infección"

---

## 3. Base de Hechos

### ¿Qué es?
Es la memoria donde se almacenan los datos específicos del problema actual.

### ¿Para qué sirve?
Para representar la situación actual que el sistema analizará.

### ¿Cómo funciona?
Se llena con datos proporcionados por el usuario o sensores.

### Ejemplo
Paciente actual: fiebre = 39°C, tos = sí

---

## 4. Motor de Inferencia

### ¿Qué es?
Es el núcleo del sistema experto que procesa la información.

### ¿Para qué sirve?
Para generar conclusiones a partir de los datos y el conocimiento.

### ¿Cómo funciona?
Aplica reglas de la base de conocimiento sobre la base de hechos.

### Ejemplo
Si hay fiebre y tos → el sistema concluye "posible gripe"

---

## 5. Módulo de Explicaciones

### ¿Qué es?
Es el componente que justifica las decisiones del sistema.

### ¿Para qué sirve?
Para que el usuario entienda cómo se llegó a una conclusión.

### ¿Cómo funciona?
Muestra las reglas y pasos utilizados por el motor de inferencia.

### Ejemplo
"Se diagnosticó gripe porque el paciente presenta fiebre y tos"

---

## 6. Interfaz de Usuario

### ¿Qué es?
Es el medio de interacción entre el usuario y el sistema experto.

### ¿Para qué sirve?
Para ingresar datos y mostrar resultados.

### ¿Cómo funciona?
A través de interfaces gráficas, formularios o aplicaciones.

### Ejemplo
Pantalla donde el usuario introduce síntomas.

---

## 7. Usuario

### ¿Qué es?
Es la persona que interactúa con el sistema.

### ¿Para qué sirve?
Para proporcionar información y recibir resultados.

### ¿Cómo funciona?
Introduce datos mediante la interfaz y recibe respuestas del sistema.

### Ejemplo
Un paciente que consulta un diagnóstico en una app médica.

---

## Conclusión

Un sistema experto combina conocimiento almacenado y datos actuales para generar conclusiones mediante un motor de inferencia, interactuando con el usuario a través de una interfaz y explicando sus decisiones para mayor comprensión.