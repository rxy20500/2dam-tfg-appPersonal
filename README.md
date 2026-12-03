# BetterYOU — Plataforma Integral de Hábitos y Productividad

**BetterYOU** es una aplicación multiplataforma desarrollada como Trabajo de Fin de Grado (DAM) orientada a ayudar a los usuarios a construir hábitos positivos, abandonar rutinas perjudiciales y organizar su día a día desde un único entorno centralizado.

---

## Funcionalidades Principales

* **Gestión de Hábitos y Sistema de Rachas:** Creación y seguimiento diario de hábitos saludables y control de hábitos a evitar, con contador de rachas activas para fomentar la constancia.
* **Planificador Personal:** Organización de tareas, objetivos y rutinas diarias con vista estructurada.
* **Asistente con Inteligencia Artificial:** Chat integrado (conectado mediante API de IA) para resolver dudas, pedir consejos de productividad o recibir recomendaciones personalizadas.
* **Comunidad y Foros:** Espacio de interacción entre usuarios para compartir avances, resolver dudas y mantener la motivación.
* **Módulo Meteorológico y Utilidades:** Consulta del tiempo integrada junto con opciones avanzadas de personalización de la interfaz.
* **Sistema de Notificaciones:** Recordatorios automáticos y alertas por correo electrónico (SMTP) para mantener el seguimiento de las rutinas.

---

## Arquitectura y Stack Tecnológico

El proyecto está dividido en una arquitectura desacoplada entre cliente y servidor para garantizar escalabilidad y mantenimiento:

* **Backend (`HabitosApp`):** Desarrollado en **C# / .NET**, encargado de la lógica de negocio, gestión de usuarios, persistencia de datos, envío de correos mediante SMTP y conexión con servicios externos.
* **Frontend (`habitosapp-client`):** Desarrollado con **JavaScript, HTML5 y CSS3**, ofreciendo una interfaz dinámica, responsiva y personalizable.
* **Integraciones y Despliegue:**
  * Consumo de APIs externas (Groq API para el asistente de IA y servicios meteorológicos).
  * Configuración preparada para despliegue en la nube mediante **Railway**.

---

## Estructura del Repositorio

* `/HabitosApp` — Código fuente del servidor y lógica principal en C#.
* `/habitosapp-client` — Aplicación cliente e interfaz de usuario (JS/CSS).
* `test_groq_api.ps1` / `test_gmail_smtp.ps1` — Scripts de pruebas para validar la integración con el modelo de IA y el servicio de notificaciones por correo.
