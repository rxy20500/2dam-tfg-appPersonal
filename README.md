# BetterYOU — Plataforma Integral de Hábitos y Productividad

**BetterYOU** es una aplicación multiplataforma desarrollada como Trabajo de Fin de Grado (DAM) orientada a ayudar a los usuarios a construir hábitos positivos, abandonar rutinas perjudiciales y organizar su día a día desde un único entorno centralizado.

---

## Funcionalidades Principales

* **Gestión de Hábitos y Sistema de Rachas:** Creación y seguimiento diario de hábitos saludables y control de hábitos a evitar, con contador de rachas activas para fomentar la constancia.
* **Planificador Personal:** Organización de tareas, objetivos y rutinas diarias con vista estructurada.
* **Asistente con Inteligencia Artificial:** Chat integrado conectado mediante API (Groq) para resolver dudas, pedir consejos de productividad o recibir recomendaciones personalizadas.
* **Comunidad y Foros:** Espacio de interacción entre usuarios para compartir avances y mantener la motivación.
* **Módulo Meteorológico y Personalización:** Consulta del tiempo integrada junto con opciones de ajuste visual de la interfaz.
* **Sistema de Notificaciones:** Recordatorios automáticos y alertas por correo electrónico (SMTP) para mantener el seguimiento de las rutinas.

---

## Demostración Visual y Arquitectura Técnica

### 1. Landing Page
Página de presentación pública de la plataforma con propuesta de valor clara y acceso directo al registro e inicio de sesión.
![Landing page](https://raw.githubusercontent.com/rxy20500/2dam-tfg-appPersonal/main/Landing%20page.png)

---

### 2. Inicio de Sesión y Autenticación
Pantalla de acceso seguro para usuarios registrados con validación de credenciales.
![Página de inicio de sesión](https://raw.githubusercontent.com/rxy20500/2dam-tfg-appPersonal/main/P%C3%A1gina%20de%20inicio%20de%20sesi%C3%B3n.png)

---

### 3. Panel Principal (Dashboard)
Vista central de usuario tras iniciar sesión, mostrando el resumen de progreso diario, rachas activas, hábitos en curso y accesos rápidos a los módulos de planificación, foros e IA.
![Página principal](https://raw.githubusercontent.com/rxy20500/2dam-tfg-appPersonal/main/P%C3%A1gina%20principal.png)

---

### 4. Modelo de Datos Relacional (PostgreSQL)
Esquema de tablas en base de datos para gestionar usuarios, hábitos, registros de rachas, publicaciones del foro y notificaciones.
![Tablas base de datos](https://raw.githubusercontent.com/rxy20500/2dam-tfg-appPersonal/main/Tablas%20base%20de%20datos.png)

---

### 5. Arquitectura del Frontend (`habitosapp-client`)
Estructura modular del cliente web separando componentes reutilizables, páginas, servicios de conexión con la API y estilos.
![Estructura de carpetas frontend](https://raw.githubusercontent.com/rxy20500/2dam-tfg-appPersonal/main/Estructura%20de%20carpetas%20frontend.png)

---

### 6. Arquitectura del Backend (`HabitosApp`)
Organización del servidor en C# / .NET siguiendo separación de responsabilidades (Controladores, Entidades, Acceso a Datos/DbContext, Migraciones y Servicios en segundo plano).
![Estructura de carpetas del backend](https://raw.githubusercontent.com/rxy20500/2dam-tfg-appPersonal/main/Estructura%20de%20carpetas%20del%20backend.png)

---

### 7. Despliegue e Infraestructura en la Nube (Railway)
Arquitectura desplegada en producción con tres servicios conectados: base de datos PostgreSQL, servidor Backend y aplicación Frontend.
![Distribución Railway](https://raw.githubusercontent.com/rxy20500/2dam-tfg-appPersonal/main/Distribuci%C3%B3n%20Railway.png)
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
