# 🗂️ Control de Versiones

## 📘 Introducción
Dentro del desarrollo de software en **TechNova Solutions S.A.S.**, se implementa un sistema de **control de versiones basado en Git**, utilizando **GitHub** como plataforma central de almacenamiento, integración y seguimiento del código fuente.

El control de versiones es esencial para:
- Mantener un historial completo de cambios.  
- Facilitar el trabajo colaborativo entre los miembros del equipo.  
- Permitir revertir errores sin perder el progreso.  
- Garantizar la integridad y trazabilidad del proyecto.

---

## ⚙️ Estructura del Repositorio

El proyecto se organiza bajo una estructura estándar:

/TechNova_Solutions/
├── main/ # Rama estable y de producción
├── develop/ # Rama principal de desarrollo
├── feature/ # Nuevas funcionalidades
├── hotfix/ # Correcciones urgentes en producción
├── docs/ # Documentación técnica y wiki
└── tests/ # Casos de prueba automatizados


---

## 🌿 Flujo de Trabajo (Git Flow)

Se utiliza el modelo **Git Flow**, adaptado para proyectos ágiles con metodología **SCRUM**:

1. **main**  
   Contiene las versiones estables liberadas al cliente o en producción.  
   Cada entrega importante se marca con una **etiqueta (tag)**, por ejemplo:  
   `v1.0.0`, `v1.1.0`, etc.

2. **develop**  
   Rama donde se integran los cambios aprobados de cada sprint.

3. **feature/**  
   Ramas temporales creadas para desarrollar nuevas funcionalidades.  
   Ejemplo: `feature/login_seguro`, `feature/dashboard`.

4. **hotfix/**  
   Ramas usadas para correcciones rápidas en producción sin interrumpir el desarrollo principal.

5. **release/**  
   Se utiliza para preparar una nueva versión antes de pasarla a `main`.  
   Aquí se realizan pruebas finales y documentación.

---

## 🔁 Ciclo de Versionamiento

1. El desarrollador crea una nueva rama desde `develop`.  
2. Realiza los cambios y pruebas locales.  
3. Sube la rama al repositorio remoto (GitHub).  
4. Envía un **pull request (PR)** para revisión.  
5. El Scrum Master o líder de desarrollo revisa y aprueba la integración.  
6. Los cambios se fusionan en `develop`.  
7. Al cierre del sprint, la rama `develop` se integra en `main` con un nuevo **tag**.

---

## 🏷️ Convención de Versionado (SemVer)

TechNova Solutions sigue la convención **Semantic Versioning (SemVer)** con el formato:


| Nivel | Descripción | Ejemplo |
|-------|--------------|----------|
| **MAJOR** | Cambios grandes o incompatibles | `v2.0.0` |
| **MINOR** | Nuevas funcionalidades sin romper compatibilidad | `v2.1.0` |
| **PATCH** | Correcciones o mejoras menores | `v2.1.1` |

Ejemplo de secuencia:

v1.0.0 → v1.1.0 → v1.1.1 → v2.0.0


---

## 🔒 Políticas y Buenas Prácticas

- Cada commit debe incluir un **mensaje descriptivo** (en presente simple).  
  Ejemplo: `Add authentication module` o `Fix bug in report generator`.  
- No se deben subir archivos compilados ni dependencias pesadas.  
- Se aplican **revisiones de código (code review)** antes de fusionar a `develop`.  
- Los commits se agrupan por tipo:
  - `feat:` nuevas funciones.  
  - `fix:` correcciones.  
  - `docs:` cambios en documentación.  
  - `style:` formato o indentación.  
  - `refactor:` reestructuración sin cambiar la funcionalidad.

---

## 🔍 Herramientas Complementarias

- **GitHub Projects:** Seguimiento visual de tareas por Sprint.  
- **GitHub Actions:** Automatización de pruebas y despliegues.  
- **GitHub Wiki:** Documentación técnica del proyecto.  
- **GitKraken / VS Code Git:** Clientes visuales para control de versiones local.

---

## 📦 Respaldo y Seguridad

- Cada rama se sincroniza con el repositorio remoto de GitHub.  
- Se generan copias automáticas semanales (backups).  
- Acceso controlado mediante autenticación de dos factores (2FA).  
- Roles definidos:
  - **Administrador:** gestión total del repositorio.  
  - **Colaborador:** acceso con permisos de commit y PR.  
  - **Visor:** lectura y comentarios en Wiki/documentación.

---

La implementación de un control de versiones estructurado con **Git y GitHub** garantiza la estabilidad, trazabilidad y eficiencia del desarrollo en **TechNova Solutions S.A.S.**  
Este sistema respalda la metodología ágil SCRUM, asegurando que cada entrega sea verificable, colaborativa y fácilmente reversible ante cualquier cambio o error.



