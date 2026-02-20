<!--
 - SPDX-FileCopyrightText: 2016-2024 Nextcloud GmbH and Nextcloud contributors
 - SPDX-FileCopyrightText: 2013-2016 ownCloud, Inc.
 - SPDX-License-Identifier: AGPL-3.0-or-later
-->
# Nextcloud Server ☁ — ¿Qué hace este código?

## Descripción general

Este repositorio contiene el código fuente del **servidor de Nextcloud**: una plataforma de almacenamiento en la nube auto-hospedada escrita principalmente en **PHP** (backend) y **TypeScript/JavaScript** (frontend).

En pocas palabras, este código te permite montar tu propio servicio de nube privada — similar a Google Drive o Dropbox — pero corriendo en tu propio servidor, bajo tu control total.

---

## ¿Qué hace exactamente?

### 📁 Gestión de archivos
Almacena, sincroniza y comparte archivos entre dispositivos y usuarios. El punto de entrada principal es `index.php`, que arranca el framework (`lib/base.php`) y despacha cada petición HTTP a los controladores correspondientes.

### 🔐 Autenticación y sesiones
Gestiona el inicio de sesión de usuarios con soporte para:
- Autenticación local (usuario/contraseña)
- LDAP / Active Directory
- Autenticación de doble factor (2FA)
- Tokens de aplicación

### 🔄 Sincronización y compartición
- Sincronización de archivos desde clientes de escritorio y móvil mediante el protocolo **WebDAV** (`remote.php`).
- Compartición de archivos y carpetas con usuarios internos o mediante enlaces públicos.

### 📦 Sistema de aplicaciones
El directorio `apps/` contiene aplicaciones integradas (correo, calendario, contactos, videoconferencia, etc.). La arquitectura permite instalar aplicaciones de terceros desde el [App Store de Nextcloud](https://apps.nextcloud.com).

### 🌐 API REST / OCS
El directorio `ocs/` expone una API compatible con OCS (Open Collaboration Services) y una API REST que permite a clientes externos interactuar con el servidor.

### ⚙️ Tareas en segundo plano
`cron.php` ejecuta tareas programadas: limpieza de archivos temporales, envío de notificaciones, indexado de búsquedas, etc.

### 🎨 Interfaz web
El frontend es una SPA (Single Page Application) construida con **Vue.js** y empaquetada con **Vite**. Los fuentes se encuentran en los subdirectorios de cada aplicación y en `core/`.

---

## Estructura principal del repositorio

| Ruta | Descripción |
|------|-------------|
| `index.php` | Punto de entrada principal de la aplicación web |
| `remote.php` | Punto de entrada para WebDAV y sincronización |
| `cron.php` | Punto de entrada para tareas programadas |
| `console.php` / `occ` | Herramienta de línea de comandos (similar a `artisan` en Laravel) |
| `lib/` | Núcleo del framework (lógica de negocio, ORM, servicios) |
| `apps/` | Aplicaciones integradas (Archivos, Compartir, Configuración, etc.) |
| `core/` | Recursos compartidos del núcleo (plantillas, CSS, JS base) |
| `config/` | Archivos de configuración (`config.php`) |
| `3rdparty/` | Dependencias de terceros gestionadas como submódulos de Git |
| `vendor-bin/` | Herramientas de desarrollo PHP (Psalm, PHP-CS-Fixer, etc.) |
| `tests/` | Suite de pruebas (unitarias, de integración y end-to-end) |

---

## Versión actual

Este fork está basado en **Nextcloud 34.0.0 dev** (rama `master`).

---

## Más información

- Documentación oficial: <https://docs.nextcloud.com>
- Código fuente original: <https://github.com/nextcloud/server>
- Licencia: **AGPL-3.0-or-later**
