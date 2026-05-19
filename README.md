# **Fundamentos de Algoritmos**

## **Git**
Guía básica de comandos Git con una estructura moderna e intuitiva.

---

### 1. Configuración inicial

- `git config --global user.name "Tu Nombre"`
- `git config --global user.email "tu@correo.com"`
- `git config --global init.defaultBranch main`

### 2. Crear o clonar un repositorio

- `git init`  
- `git clone <url-del-repositorio>`

### 3. Estado del proyecto

- `git status`  
- `git diff`  
- `git diff --staged`

### 4. Guardar cambios

- `git add .`  
- `git add <archivo>`  
- `git commit -m "Mensaje de commit claro y corto"`

### 5. Trabajar con ramas

- `git branch`  
- `git branch <nombre-rama>`  
- `git switch <nombre-rama>`  
- `git switch -c <nombre-rama>`  

### 6. Fusionar ramas

- `git merge <rama>`  
- `git rebase <rama-base>`

### 7. Conectar con el remoto

- `git remote add origin <url-del-repositorio>`
- `git push -u origin main`
- `git push`  
- `git pull`

### 8. Historial y recuperación

- `git log --oneline --graph --decorate --all`
- `git restore <archivo>`  
- `git restore --staged <archivo>`
- `git checkout -- <archivo>`  

### 9. Buenas prácticas

- Escribe mensajes de commit descriptivos
- Usa ramas para funcionalidades o correcciones separadas
- Revisa `git status` antes de commitear
- Haz `git pull` antes de comenzar a trabajar

---

## Atajo moderno (workflow recomendado)

1. `git switch -c <rama-nueva>`
2. `git add .`
3. `git commit -m "Descripción breve"`
4. `git push -u origin <rama-nueva>`
5. Crear pull request / merge request

