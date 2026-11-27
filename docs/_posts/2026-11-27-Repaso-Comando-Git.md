---
layout: post
title: "Repaso de Comandos Git y GitHub"
---

# Repaso de Comandos Git y GitHub

## Bloque 1: Uso Básico y Repositorio Local

### Paso 1: Iniciar y comprobar repositorio
* `git init` — Inicializa un repositorio local de Git (crea la carpeta oculta `.git`).
* `ls -la` — Lista todos los archivos del directorio, incluidos los ocultos, para comprobar si existe `.git`.
* `git status` — Muestra el estado actual del repositorio (archivos modificados, preparados o sin seguimiento).

### Paso 2: Configuración de identidad
* `git config --global user.email "tu@email.com"` — Configura tu correo electrónico de forma global.
* `git config --global user.name "Tu Nombre"` — Configura tu nombre de usuario de forma global.
* `git config user.name` — Comprueba el nombre de usuario configurado.
* `git config user.email` — Comprueba el correo electrónico configurado.

### Paso 3: Área de preparación (Staging)
* `git add <archivo>` — Añade un archivo específico al área de preparación.
* `git add <archivo1> <archivo2>` — Añade varios archivos específicos a la vez.
* `git add .` — Añade todos los archivos nuevos o modificados al área de preparación.
* `git rm --cached <archivo>` — Saca un archivo del área de preparación sin borrarlo del ordenador.
* `git rm --cached -r .` — Saca de forma recursiva todos los archivos del área de preparación.

### Paso 4: Guardar cambios e historial
* `git commit -m "mensaje"` — Guarda los cambios preparados en el historial con un mensaje descriptivo.
* `git diff` — Muestra las diferencias exactas de los cambios realizados antes de prepararlos.
* `git log` — Muestra el historial de commits realizados (código SHA, autor, fecha y mensaje).

---

## Bloque 2: Repositorios Remotos (GitHub)

### Paso 1: Clonar y conectar repositorios
* `git clone <url>` — Descarga un repositorio remoto completo a tu ordenador y configura automáticamente `origin`.
* `git remote add origin <url>` — Vincula tu repositorio local con un repositorio remoto vacío en GitHub.
* `git remote -v` — Muestra las URLs remotas configuradas para descargar (`fetch`) y subir (`push`).
* `git branch -M main` — Renombra la rama principal actual a `main`.

### Paso 2: Sincronizar cambios
* `git push -u origin <rama>` — Sube tus commits locales a la rama remota por primera vez y las vincula.
* `git push` — Envía los nuevos commits locales al repositorio remoto.
* `git pull` — Descarga los cambios del repositorio remoto y los integra en tu rama local.

---

## Bloque 3: Trabajo con Ramas y Fusiones (Merge)

### Paso 1: Gestión y navegación de ramas
* `git branch` — Lista las ramas locales y marca con un asterisco (`*`) en cuál estás situado.
* `git checkout -b <nombre-rama>` / `git switch -c <nombre-rama>` — Crea una nueva rama y cambia a ella automáticamente.
* `git checkout <nombre-rama>` / `git switch <nombre-rama>` — Cambia de la rama actual a otra rama existente.

### Paso 2: Fusionar ramas
* `git merge <nombre-rama>` — Integra los cambios y el historial de la rama indicada dentro de la rama en la que te encuentras situado.

---

## Bloque 4: Entorno Docker (Jekyll)

* `docker compose config --quiet` — Comprueba que la sintaxis del archivo `docker-compose.yml` es correcta (si no devuelve nada, está bien).
* `docker compose up -d` — Levanta y ejecuta los contenedores en segundo plano.