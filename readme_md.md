# 📅 Gestor de Turnos y Guardias 24h (PWA)

Aplicación web progresiva (**PWA**) diseñada para gestionar y sincronizar en tiempo real los turnos rotativos de guardias de 24 horas entre los 6 integrantes de la Central Eléctrica.

---

## 🚀 Características Principales

* **Autenticación Segura por PIN:**
  * Acceso rápido para los 6 compañeros con **PIN de 4 dígitos** (por defecto `1234`).
  * Acceso de **Administrador con PIN de 6 dígitos** (por defecto `123456`).
  * Sesión mantenida en el dispositivo para evitar reintroducir el PIN constantemente, con opción de cerrar sesión manualmente.

* **Sincronización en Tiempo Real (Supabase):**
  * Conexión directa a base de datos PostgreSQL en la nube con tecnología WebSocket (y fallback por sondeo).
  * Cualquier permuta solicitada o aprobada por un compañero se actualiza **al instante** en las pantallas y móviles de todos los demás integrantes.

* **Calendario Rotativo Continuo (Ciclo de 6 días):**
  * Cálculo dinámico del cuadrante a partir de la fecha base del **23 de noviembre de 2026** asignada a Alberto Mambrilla.

* **Validación Anti-Conflictos (Regla de las 48h Consecutivas):**
  * Verifica si el solicitante realmente tiene asignada la guardia de la fecha seleccionada.
  * Comprueba si el compañero destinatario tiene guardia el día solicitado.
  * **Bloqueo de 48h:** Impide cualquier permuta que implique que alguno de los dos integrantes realice dos guardias de 24h consecutivas (revisando días anteriores y posteriores a las fechas solicitadas).

* **Notificaciones por WhatsApp:**
  * Genera avisos en un clic para notificar al compañero sobre una nueva solicitud de permuta.
  * Permite notificar al Administrador cuando una permuta es aceptada.

* **Exportación de Datos (Excel / CSV):**
  * Descarga directa del cuadrante completo del mes y del balance de guardias/horas trabajadas por integrante.

* **Modo Administrador (Ajustes Manuales):**
  * Permite forzar o reasignar guardias en fechas específicas directamente sobre el calendario.

* **PWA / Instalable en Móviles:**
  * Soporte nativo para agregar a la pantalla de inicio en Android (Chrome) e iOS (Safari).

---

## 👥 Equipo y Rotación (6 Integrantes)

1. **Alberto Mambrilla** (AM)
2. **Rubén Arocha** (RA)
3. **Román Delgado** (RD)
4. **Jesús Arencibia** (JA)
5. **Manuel Huerta** (MH)
6. **Samuel Díaz** (SD)

---

## 🔐 Claves y PINs de Acceso (Por Defecto)

| Usuario | Rol | Tipo de PIN | PIN Por Defecto |
| :--- | :--- | :--- | :--- |
| **Compañeros (AM, RA, RD, JA, MH, SD)** | Usuario | 4 dígitos | `1234` |
| **Administrador** | Admin | 6 dígitos | `123456` |

---

## 🛠️ Tecnologías Utilizadas

* **HTML5 / JavaScript ES6:** Arquitectura *Single File App* ultraligera.
* **Tailwind CSS:** Diseño responsivo y moderno (vía CDN).
* **Supabase JS Client:** Base de datos PostgreSQL en tiempo real y persistencia cloud.
* **Lucide Icons:** Iconografía vectorial moderna.

---

## 📲 Instalación en el Móvil

1. Abre el enlace de la web desde tu navegador móvil (ej. **GitHub Pages**).
2. En Android (Chrome): Pulsa el menú de tres puntos `⋮` y selecciona **"Añadir a la pantalla de inicio"**.
3. En iOS (Safari): Pulsa el botón **Compartir** y selecciona **"Añadir a la pantalla de inicio"**.