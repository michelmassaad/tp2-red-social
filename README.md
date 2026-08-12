<div align="center">

# 👥 Tribu — Red Social

**Red social full-stack con feed en tiempo real, panel de administración con analítica, y autenticación segura por cookies httpOnly.**

[![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)](https://angular.dev)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com)
[![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://mongodb.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org)

[![Live Demo](https://img.shields.io/badge/Live_Demo-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://tribu-red-social-michelmassaads-projects.vercel.app/login)
[![Backend API](https://img.shields.io/badge/Backend_API-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://michel-massaad-tp2-prog4-2026-c1.onrender.com/api)

</div>

---

## 📸 Capturas

> _Agregar screenshots del feed, el perfil y el dashboard de estadísticas acá._

---

## ✨ Qué hace

Tribu es una red social completa: los usuarios se registran, publican, comentan y se dan "me gusta" en tiempo real. Tiene un panel de administración separado con gestión de usuarios y un dashboard de estadísticas con gráficos generados a partir de agregaciones de MongoDB — no es un CRUD de juguete, tiene los problemas reales de cualquier app en producción: sesiones que expiran, cookies entre dominios distintos, permisos por rol, y validación contra entradas maliciosas.

- 🧵 **Feed de publicaciones** con orden por fecha o por popularidad, paginación "ver más", y actualización optimista al dar like (la UI responde antes de que vuelva la respuesta del servidor)
- 💬 **Comentarios** editables, con badge de "editado" y carga paginada
- 🔐 **Autenticación por cookies httpOnly** (no localStorage) con expiración de sesión, aviso previo y renovación de token sin perder el trabajo
- 👑 **Panel de administración**: gestión de usuarios (alta, baja lógica, cambio de perfil) y dashboard con 3 gráficos (Chart.js) sobre publicaciones y comentarios, con selector de rango de fechas
- 📱 **PWA instalable**, con service worker y funcionamiento básico offline
- 🖼️ Subida de imágenes a **Cloudinary**, tanto en publicaciones como en foto de perfil

---

## 🔒 Seguridad

Durante el desarrollo se identificó y corrigió una **vulnerabilidad de escalación de privilegios**: el endpoint público de registro aceptaba un campo `perfil` sin restricciones, permitiendo que cualquiera se autoasignara el rol de administrador saltándose el formulario. Se resolvió eliminando ese campo del DTO de registro público — el rol de administrador solo puede asignarse desde el panel de administración, protegido por `AuthGuard` + `AdminGuard`.

También se endurecieron las validaciones de entrada (largo máximo y caracteres permitidos en nombre, usuario, títulos y descripciones) después de que una entrada con texto extremadamente largo rompiera el layout visual de la app.

---

## 🛠️ Stack Tecnológico

**Frontend**
- Angular 21 — Standalone Components, Signals, Computed, Reactive Forms, Lazy Loading
- Bootstrap 5 + Bootstrap Icons
- Chart.js para los gráficos del dashboard
- Angular PWA (`@angular/pwa`) — app instalable con service worker
- Pipes y directivas propias (ver detalle en el historial de desarrollo)

**Backend**
- NestJS 11 — módulos, controllers y services
- MongoDB Atlas + Mongoose, con aggregation pipelines (`$match`, `$group`, `$lookup`) para las estadísticas — el cálculo se hace en la base, no en memoria
- JWT en cookies HttpOnly (protección contra XSS: el token nunca es accesible desde JavaScript)
- bcryptjs para el hash de contraseñas
- Cloudinary para almacenamiento de imágenes
- class-validator para las DTOs

**Despliegue**
- Frontend: Vercel (SPA estática con CDN global). Un rewrite en `vercel.json` proxea `/api/*` hacia el backend de Render, para que el navegador trate todo como mismo origen — evita que la cookie de sesión se bloquee como "cookie de terceros" en Safari, Firefox o modo incógnito de Chrome.
- Backend: Render (servidor Node.js)

---

## 🔐 Cómo funciona la autenticación

- El JWT vive en una cookie **HttpOnly** (no en `localStorage`) — invisible para JavaScript, protección directa contra XSS.
- Gracias al proxy de Vercel, el frontend y el backend se comportan como el mismo origen ante el navegador, así que la cookie usa `sameSite: 'lax'` sin problemas de bloqueo entre dominios.
- Los tokens expiran a los 15 minutos. Al recargar la página, el frontend llama a `/api/auth/me` para verificar si la sesión sigue vigente.
- A los 10 minutos aparece un modal avisando que quedan 5 minutos, con opción de extender la sesión (`/api/auth/refrescar` genera un token nuevo y reinicia el contador). Si no se responde, la sesión se cierra sola.
- Un interceptor global captura cualquier respuesta 401 y redirige al login automáticamente, sin intervención del usuario.
- El JWT incluye el `perfil` del usuario, que el `AdminGuard` usa para proteger las rutas exclusivas de administrador.

---

## 👤 Roles de usuario

| Acción | Usuario | Administrador |
|---|:---:|:---:|
| Crear / editar / eliminar publicaciones propias | ✅ | ✅ |
| Eliminar publicaciones de otros usuarios | ❌ | ✅ |
| Comentar / editar comentarios propios | ✅ | ✅ |
| Acceder al Dashboard de Usuarios | ❌ | ✅ |
| Acceder al Dashboard de Estadísticas | ❌ | ✅ |
| Crear, deshabilitar y habilitar usuarios | ❌ | ✅ |

---

## 🚀 Correrlo en local

```bash
# Backend
cd backend
npm install
# Creá un .env con, como mínimo:
#   MONGODB_URI=<tu connection string de MongoDB Atlas>
#   FRONTEND_URL=http://localhost:4200
#   JWT_SECRET=<una clave secreta cualquiera>
#   CLOUDINARY_CLOUD_NAME=<tu cloud name>
#   CLOUDINARY_API_KEY=<tu api key>
#   CLOUDINARY_API_SECRET=<tu api secret>
npm run start:dev

# Frontend (en otra terminal)
cd frontend
npm install
npm start
```

> ⚠️ El backend en producción corre en el plan gratuito de Render. Si el primer request tarda hasta 60 segundos, es el "cold start" del servidor durmiéndose por inactividad — los requests siguientes son inmediatos.

---

## 📁 Estructura del proyecto

```
tp2-red-social/
├── frontend/          ← Angular 21
│   ├── src/
│   │   ├── app/           ← rutas, configuración e interceptores
│   │   ├── components/
│   │   │   ├── login/
│   │   │   ├── registro/
│   │   │   ├── navbar/
│   │   │   ├── cargando/         ← pantalla de carga inicial
│   │   │   ├── publicaciones/    ← feed con paginación y likes
│   │   │   ├── publicacion/      ← publicación individual con comentarios
│   │   │   ├── mi-perfil/
│   │   │   ├── tarjeta-publicacion/ ← componente reutilizable con comentarios
│   │   │   └── dashboard/        ← solo admin
│   │   │       ├── usuarios/         ← listado + alta + baja/alta lógica
│   │   │       └── estadisticas/     ← 3 gráficos Chart.js
│   │   ├── services/
│   │   ├── guards/                   ← auth, guest, admin
│   │   ├── pipes/                    ← fechaRelativa, truncar, primeraMayuscula
│   │   ├── directives/               ← highlight, autoFocus, clickFuera
│   │   ├── models/        ← interfaces TypeScript
│   │   ├── environments/  ← URLs por entorno
│   │   ├── manifest.webmanifest      ← PWA
│   │   └── ngsw-config.json          ← PWA
│   └── vercel.json
│
└── backend/           ← NestJS 11
    └── src/
        ├── auth/
        │   ├── guards/            ← auth.guard.ts, admin.guard.ts
        │   ├── controller, service, DTOs
        ├── usuarios/
        ├── publicaciones/
        │   └── comentarios/
        ├── estadisticas/          ← aggregation pipelines de MongoDB
        └── cloudinary/            ← servicio de upload
```

---

<details>
<summary><strong>📖 Historial de desarrollo, sprint por sprint (click para expandir)</strong></summary>

### Sprint #1 ✅

**Frontend:**
- Pantallas: Registro, Login, Publicaciones (placeholder), Mi Perfil (placeholder)
- Formulario de Login con validaciones: correo o nombre de usuario, mínimo 8 caracteres, una mayúscula y un número
- Formulario de Registro con todos los campos requeridos: nombre, apellido, correo, nombre de usuario, contraseña, repetir contraseña, fecha de nacimiento, descripción breve e imagen de perfil
- Navegación entre pantallas sin límites de accesibilidad
- Favicon propio
- Botones con tres estados visuales (normal / cargando / éxito)
- Deploy en Vercel

**Backend:**
- Módulos: Autenticación, Usuarios, Publicaciones
- `POST /api/auth/registro` — recibe FormData, valida con DTOs, encripta contraseña con bcryptjs, sube imagen a Cloudinary y guarda URL en MongoDB
- `POST /api/auth/login` — valida credenciales (correo o username), compara hash, genera JWT y lo setea en cookie HttpOnly
- `GET /api/auth/me` — verifica la cookie y devuelve los datos del usuario (para restaurar sesión al recargar)
- `POST /api/auth/logout` — borra la cookie del browser
- Deploy en Render

### Sprint #2 ✅

**Frontend:**
- Feed de publicaciones ordenado por fecha por defecto
- Cambio de ordenamiento a "más gustados" con feedback visual (spinner en botón mientras carga)
- Paginación tipo "load more" — carga 10 publicaciones y agrega más con el botón "Ver más"
- Cada publicación renderizada con el componente `TarjetaPublicacion`
- Dar y quitar me gusta con actualización optimista (la UI responde al instante)
- Eliminar publicaciones propias con modal de confirmación (sin `confirm()`)
- Crear publicaciones con título, descripción e imagen opcional
- Sección de comentarios en cada tarjeta (visualización preparada para Sprint 3)
- Mi Perfil: avatar, nombre, datos completos del usuario y últimas 3 publicaciones
- Navbar que detecta si estás en login/registro para no cambiar de estado durante la navegación

**Backend:**
- `POST /api/publicaciones` — crea publicación con imagen opcional en Cloudinary
- `GET /api/publicaciones` — lista publicaciones con parámetros `offset`, `limit`, `ordenarPor` (fecha/likes) y `autorId`
- `GET /api/publicaciones/:id` — obtiene una publicación por ID
- `DELETE /api/publicaciones/:id` — baja lógica, solo el autor o un administrador
- `POST /api/publicaciones/:id/like` — agrega like (un like por usuario)
- `DELETE /api/publicaciones/:id/like` — elimina like (solo si el usuario lo había dado)
- Respuestas con status HTTP correctos: 201, 200, 400, 401, 403, 404, 409

### Sprint #3 ✅

**Frontend:**
- Pantalla de carga — al iniciar la app muestra un spinner y valida el token contra el backend. Si es válido redirige al feed, si no al login
- Página de publicación individual (`/publicacion/:id`) — muestra la publicación completa con todos sus comentarios, formulario para comentar y opción de editar comentarios propios
- Comentarios en el feed — cada tarjeta permite ver, escribir y editar comentarios sin salir de la pantalla principal, con paginación "Ver más"
- Edición de comentarios — el autor puede editar su propio comentario. Los editados muestran el badge "editado"
- Timer de sesión — al iniciar sesión arranca un contador de 10 minutos. Al llegar, aparece un modal avisando que quedan 5 minutos y preguntando si desea extender la sesión
- Cierre automático — si el usuario no responde al modal en 5 minutos, la sesión se cierra automáticamente
- Interceptor de 401 — si cualquier request devuelve un error 401, Angular redirige automáticamente al login sin intervención del usuario
- Refrescar token — si el usuario acepta extender la sesión, se genera un nuevo token con 15 minutos más de vigencia y el timer se reinicia

**Backend:**
- `POST /api/publicaciones/:id/comentarios` — agrega un comentario a una publicación con el usuario y la fecha
- `PUT /api/publicaciones/:id/comentarios/:comentarioId` — edita el contenido de un comentario y marca `modificado: true`
- `GET /api/publicaciones/:id/comentarios` — lista los comentarios de una publicación paginados, ordenados por más recientes primero
- `POST /api/auth/autorizar` — valida si el token en la cookie es válido y devuelve los datos del usuario (401 si expiró)
- `POST /api/auth/refrescar` — valida el token actual y genera uno nuevo con 15 minutos adicionales de vigencia

### Sprint #4 ✅

**Frontend:**
- Permisos de administrador en publicaciones — un usuario con perfil `administrador` ve habilitado el botón "Eliminar" en cualquier publicación, no solo en las propias
- Dashboard de Usuarios (`/dashboard/usuarios`, solo admin) — listado completo, formulario para crear nuevos definiendo el perfil, y acciones para deshabilitar/habilitar cada cuenta
- Dashboard de Estadísticas (`/dashboard/estadisticas`, solo admin) — tres gráficos con Chart.js (torta, líneas y barras), todos con selector de rango de fechas
- 3 Pipes propias: `fechaRelativa`, `truncar`, `primeraMayuscula`
- 3 Directivas propias: `appHighlight`, `appAutoFocus`, `appClickFuera`
- PWA — la app se puede instalar como aplicación nativa, con manifest, ícono propio y service worker

**Backend:**
- `AdminGuard` — verifica que el `perfil` del JWT sea `administrador`, encadenado después de `AuthGuard`
- `GET /api/usuarios`, `POST /api/usuarios`, `DELETE /api/usuarios/:id`, `POST /api/usuarios/:id/habilitar` — gestión completa de usuarios (solo admin)
- `GET /api/estadisticas/publicaciones-por-usuario`, `/comentarios-por-dia`, `/comentarios-por-publicacion` — las tres con aggregation pipelines de MongoDB

</details>

---

<div align="center">

**Michel Massaad** — [Portfolio](https://michelmassaad.github.io/Portafolio_Michel_Massaad/) · [LinkedIn](https://linkedin.com/in/michel-massaad) · [GitHub](https://github.com/michelmassaad)

</div>