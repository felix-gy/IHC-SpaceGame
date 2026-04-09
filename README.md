# Proyeto del curso Interacción Humano Computador

---

La versión exacta de Unity está en:

```
ProjectSettings/ProjectVersion.txt
```

# 2. Descargar el proyecto

Abrir una terminal y ejecutar:

```bash
git clone https://github.com/felix-gy/IHC-Project.git
```

Entrar a la carpeta del proyecto:

```bash
cd IHC-SpaceGame
```

---

# 3. Abrir el proyecto en Unity

1. Abrir **Unity Hub**
2. Click en **Add Project**
3. Seleccionar la carpeta del proyecto:

```
IHC-SpaceGame
```

4. Abrir el proyecto con la versión correcta de Unity.

La primera vez Unity generará automáticamente:

```
Library/
Temp/
Logs/
```

Estas carpetas **no están en Git** porque se crean automáticamente.

---

# 4. Ejecutar el juego

Dentro de Unity:

1. Abrir la escena principal
2. Presionar el botón:

```
▶ Play
```

---

# 5. Cómo trabajar en equipo

Antes de empezar a trabajar:

```bash
git pull
```

Después de hacer cambios:

```bash
git add .
git commit -m "Descripción de los cambios"
git push
```

---

# 6. No subir estas carpetas

Estas carpetas **NO deben subirse al repositorio**:

```
Library/
Temp/
Build/
Logs/
```

Estas carpetas están ignoradas por `.gitignore`.

---

# 7. Estructura del proyecto

```
Assets/           Scripts, modelos, escenas y recursos
Packages/         Paquetes de Unity
ProjectSettings/  Configuración del proyecto
```
