# 🚀 Fundamentos de Algoritmos

![GitHub repo size](https://img.shields.io/badge/Gu%C3%ADa-Git-blue?style=for-the-badge&logo=git)
![Git Branch](https://img.shields.io/badge/Branch-main-brightgreen?style=for-the-badge)

> Una referencia visual y práctica para trabajar con Git en proyectos de algoritmos.

---

## 🎯 Introducción
Esta guía es ideal para estudiantes y desarrolladores que quieren un flujo de trabajo Git sencillo, efectivo y organizado. Está pensada para proyectos académicos y ejercicios de algoritmos.

## 🛠️ Comandos esenciales de Git

### 1. Configuración inicial
Configura tu identidad y la rama principal:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu@correo.com"
git config --global init.defaultBranch main
```

### 2. Iniciar o clonar un proyecto

```bash
git init

git clone <url-del-repositorio>
```

### 3. Ver el estado del repositorio

```bash
git status
git diff
git diff --staged
```

### 4. Guardar cambios

```bash
git add .
git add <archivo>
git commit -m "Mensaje de commit claro y corto"
```

---

## 🌿 Ramas y colaboración

### 5. Trabajar con ramas

```bash
git branch
git branch <nombre-rama>
git switch <nombre-rama>
git switch -c <nombre-rama>
```

> Usa ramas para separar funcionalidades, correcciones y experimentos.

### 6. Fusionar y reorganizar cambios

```bash
git merge <rama>
git rebase <rama-base>
```

---

## ☁️ Conexión remota

### 7. Enlazar con el repositorio remoto

```bash
git remote add origin <url-del-repositorio>
git push -u origin main
git push
git pull
```

> Recuerda sincronizar con el remoto antes de comenzar y antes de finalizar tus tareas.

---

## 🔄 Historial y recuperación

```bash
git log --oneline --graph --decorate --all
git restore <archivo>
git restore --staged <archivo>
git checkout -- <archivo>
```

> Estos comandos te ayudan a revisar el historial y recuperar cambios cuando lo necesites.

---

## ✅ Buenas prácticas

- Escribe mensajes de commit descriptivos.
- Trabaja en ramas separadas para cada cambio importante.
- Revisa `git status` antes de cada commit.
- Haz `git pull` antes de empezar y antes de subir tus cambios.
- Mantén el historial limpio y ordenado.

---

## ⚡ Workflow recomendado

1. `git switch -c <rama-nueva>`
2. `git add .`
3. `git commit -m "Descripción breve"`
4. `git push -u origin <rama-nueva>`
5. Crear pull request / merge request

---

