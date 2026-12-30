<div align="center">

# Jordy Parra

**Backend Developer · PHP/Laravel · PostgreSQL · Linux**

Construyo sistemas web en producción, automatización de reportes y APIs con enfoque en mantenibilidad y rendimiento.

[![Portafolio](https://img.shields.io/badge/Portafolio-GitHub_Pages-111827?style=for-the-badge)](https://jordy-d-parra.github.io/mi-portafolio/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-jordanys--parra--tigrera-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/jordanys-parra-tigrera/)

</div>

---

## Stack técnico

| Capa | Herramientas |
| :--- | :--- |
| **Backend** | PHP, Laravel |
| **Bases de datos** | PostgreSQL, MySQL, MariaDB |
| **Frontend** | HTML5, CSS3, JavaScript, Bootstrap |
| **Calidad y flujo** | Git, GitHub, PHPUnit, k6 |
| **Entorno** | Linux (administración de servidores y flujo CLI) |

---

## Línea de tiempo de proyectos

> Haz clic en cada proyecto para desplegar el contexto, lo que aprendí y qué mejoraría hoy.

<details>
  <summary><strong>2025 · SICAP UPEL</strong> — Sistema de asistencia y horarios (PHP, JS, Bootstrap, MariaDB)</summary>
  <br>
  <ul>
    <li><strong>Qué resolvió:</strong> control de asistencia de personal y gestión de horarios institucionales para la extensión San Felipe de la UPEL, con roles diferenciados.</li>
    <li><strong>Qué aprendí:</strong> llevar un sistema desde cero hasta uso real, manejar sesiones, formularios complejos y reportes básicos, y entender por qué la estructura importa tanto como que "funcione".</li>
    <li><strong>Qué cambiaría hoy:</strong> consolidar una sola conexión a la base de datos, evitar duplicar controladores por miedo a romper el código (corregir sobre la misma base usando ramas de Git), sacar scripts de diagnóstico del árbol público y hashear contraseñas desde el día uno.</li>
  </ul>
</details>

<details>
  <summary><strong>2026 · SIGIET</strong> — Gestión de inventario y soporte técnico (Laravel, PostgreSQL, IMAP)</summary>
  <br>
  <ul>
    <li><strong>Qué resolvió:</strong> sistema integral desplegado para la Gobernación del Estado Yaracuy con 34 migraciones, gestión de correo por IMAP, permisos dinámicos por rol y generación de 13 reportes distintos en PDF/Excel (más 3 actas transaccionales enviadas por correo).</li>
    <li><strong>Qué aprendí:</strong> arquitectura escalable en Laravel, diseño de esquemas relacionales robustos, automatización de flujos y pruebas de carga/concurrencia con PHPUnit y k6.</li>
    <li><strong>Estado:</strong> desplegado en <a href="https://sigiet.alwaysdata.net" target="_blank">sigiet.alwaysdata.net</a>.</li>
  </ul>
</details>

<details>
  <summary><strong>Actual · API GitHub + Portafolio</strong> — Automatización de catálogo (Laravel API, caché JSON/MySQL)</summary>
  <br>
  <ul>
    <li><strong>Qué resolvió:</strong> consume la API de GitHub para obtener metadatos de mis repositorios y los almacena en caché (JSON y MySQL), manteniendo actualizado mi portafolio sin tener que editar tarjetas a mano.</li>
    <li><strong>Qué aprendí:</strong> el valor real de delegar tareas repetitivas a una API externa, desacoplar la fuente de datos de la vista y manejar caché para no golpear límites de peticiones ni ralentizar la carga.</li>
    <li><strong>Qué mejoraría:</strong> invalidación de caché más fina (TTL por repositorio o webhooks) y manejo explícito de fallos cuando la API externa tarda en responder.</li>
  </ul>
</details>

---

## Notas de campo · Lecciones que me dejó el camino

> [!NOTE]
> Un registro breve y honesto de errores que cometí al principio y cómo cambié mi forma de trabajar para no repetirlos.

* **No duplicar código por miedo a romperlo:** Al principio, cuando algo fallaba, creaba archivos nuevos con nombres parecidos en lugar de corregir el original. Hoy uso ramas de Git y mantengo una única fuente de verdad.
* **Higiene del repositorio desde el día uno:** Los scripts de prueba, archivos de diagnóstico y volcados de base de datos con datos sensibles nunca deben vivir en un repositorio público.
* **Seguridad básica no negociable:** Credenciales fuera del código (`.env`) y contraseñas siempre con `password_hash()` / bcrypt, sin excepciones.
* **Delegar en APIs y caché:** Si una tarea es repetitiva (como actualizar el catálogo de proyectos), vale la pena automatizarla con una API y una capa de caché antes que mantenerla a mano.

---

<div align="center">

**¿Hablamos de backend, bases de datos o Linux?**

[![Portafolio](https://img.shields.io/badge/Ver_Portafolio-111827?style=flat-square)](https://jordy-d-parra.github.io/mi-portafolio/)
[![LinkedIn](https://img.shields.io/badge/Conectar_en_LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/jordanys-parra-tigrera/)

</div>