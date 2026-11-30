# MeetAndGig | Portfolio showcase

**MeetAndGig** es una plataforma para descubrir artistas, reservar experiencias online, asistir a conciertos y participar en transmisiones en vivo.

[Visitar MeetAndGig](https://meetandgig.com)

![Captura local de la página Cómo funciona de MeetAndGig](assets/meetandgig-how-it-works.png)

*Vista local del frontend, sin conexión al backend. / Local frontend view, captured without a backend connection.*

> Este repositorio presenta el producto y su arquitectura a nivel general. El código fuente permanece privado.

## Producto

- Perfiles públicos de artistas, búsqueda y seguimiento.
- Reservas de experiencias online, con pagos y reseñas.
- Conciertos con tickets, acceso a transmisiones y donaciones.
- Dashboards para fans, artistas y administración.
- Notificaciones, chat en vivo, moderación y retiros para artistas.

## Arquitectura

Diagrama simplificado de los principales componentes:

```mermaid
flowchart LR
  Fan[Fans y artistas] --> Web[Web · Next.js y React]
  Web --> API[API · NestJS]
  API --> Data[(PostgreSQL · Prisma)]
  API --> Queue[Redis · BullMQ]
  Web <--> Realtime[Tiempo real · Socket.IO]
  API --> Media[MediaMTX y Cloudinary]
  API --> Integrations[Flow · Zoom · Google OAuth · Resend]
```

La aplicación está organizada como monorepo con **pnpm workspaces** y **Turborepo**. `apps/web` contiene la aplicación Next.js, `apps/api` la API y los jobs, y `packages/*` reúne código compartido.

## Decisiones técnicas

- **Separar interfaz y API:** permite desarrollar y desplegar el producto web y sus servicios de backend con responsabilidades claras.
- **Compartir código desde paquetes del monorepo:** mantiene tipos, UI y configuración reutilizables entre aplicaciones.
- **Procesar tareas en segundo plano:** BullMQ y Redis desacoplan trabajos que no necesitan bloquear una solicitud web.
- **Usar canales en tiempo real para interacciones activas:** Socket.IO da soporte a chat y actualizaciones en vivo.
- **Mantener secretos fuera del repositorio público:** la configuración local usa variables de entorno; este showcase no contiene credenciales ni código propietario.

## Calidad y desarrollo

El proyecto incluye comandos separados para compilar, revisar tipos y ejecutar pruebas de web y API:

```bash
pnpm build
pnpm typecheck
pnpm --filter @meetandgig/web test
pnpm --filter @meetandgig/api test
```

## Tecnologías

**Web:** Next.js 15, React, Tailwind CSS  
**API y datos:** NestJS, Prisma, PostgreSQL  
**Tiempo real y trabajos:** Socket.IO, BullMQ, Redis  
**Media e integraciones:** MediaMTX, Cloudinary, Flow, Zoom, Google OAuth, Resend

---

# MeetAndGig | Portfolio showcase

**MeetAndGig** is a platform for discovering artists, booking online experiences, attending concerts, and joining live streams.

[Visit MeetAndGig](https://meetandgig.com)

> This repository presents the product and its high-level architecture. The source code remains private.

## Product

- Public artist profiles, search, and following.
- Online experience bookings with payments and reviews.
- Concert tickets, stream access, and donations.
- Separate dashboards for fans, artists, and administrators.
- Notifications, live chat, moderation, and artist payouts.

## Architecture

A simplified view of the main components:

```mermaid
flowchart LR
  Fan[Fans and artists] --> Web[Web · Next.js and React]
  Web --> API[API · NestJS]
  API --> Data[(PostgreSQL · Prisma)]
  API --> Queue[Redis · BullMQ]
  Web <--> Realtime[Real-time · Socket.IO]
  API --> Media[MediaMTX and Cloudinary]
  API --> Integrations[Flow · Zoom · Google OAuth · Resend]
```

The application is organized as a monorepo with **pnpm workspaces** and **Turborepo**. `apps/web` contains the Next.js application, `apps/api` the API and jobs, and `packages/*` shared code.

## Technical decisions

- **Separate the web interface and API:** gives the product UI and backend services clear responsibilities.
- **Share code through monorepo packages:** keeps types, UI, and configuration reusable across applications.
- **Run background tasks asynchronously:** BullMQ and Redis handle work that should not block a web request.
- **Use real-time channels for active interactions:** Socket.IO supports chat and live updates.
- **Keep secrets out of the public repository:** local configuration uses environment variables; this showcase contains no credentials or proprietary source code.

## Quality and development

The project has separate commands for builds, type checking, and web and API tests:

```bash
pnpm build
pnpm typecheck
pnpm --filter @meetandgig/web test
pnpm --filter @meetandgig/api test
```

## Technologies

**Web:** Next.js 15, React, Tailwind CSS  
**API and data:** NestJS, Prisma, PostgreSQL  
**Real-time and jobs:** Socket.IO, BullMQ, Redis  
**Media and integrations:** MediaMTX, Cloudinary, Flow, Zoom, Google OAuth, Resend

