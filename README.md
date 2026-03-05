# Docker Multi-Container Network & Volume Showcase (Caso 1)

Este proyecto, **Caso 1**, demuestra una arquitectura de contenedores Docker con una configuración específica de redes (networks) y un volumen compartido (volumes). Implementa 4 contenedores independientes basados en Alpine Linux que interactúan entre sí bajo restricciones de red controladas.

## 🚀 Arquitectura del Proyecto

El archivo `docker-compose.yml` despliega los siguientes componentes:

### � Contenedores (Servicios)

- **Container 1 (`nino_cordova_container_1`)**: Conectado únicamente a la red 1. Crea el archivo `archivo_container_1.txt` en el volumen compartido.
- **Container 2 (`nino_cordova_container_2`)**: Conectado a la red 1 y la red 2 (actúa como puente entre ambas redes). Crea el archivo `archivo_container_2.txt` en el volumen compartido.
- **Container 3 (`nino_cordova_container_3`)**: Conectado únicamente a la red 2. Crea el archivo `archivo_container_3.txt` en el volumen compartido.
- **Container 4 (`nino_cordova_container_4`)**: Conectado únicamente a la red 3 (aislado de los otros contenedores a nivel de red). Crea el archivo `archivo_container_4.txt` en el volumen compartido.

### 🌐 Redes (Networks)

Se definen 3 redes de tipo `bridge` independientes:

- `nino_cordova_1`
- `nino_cordova_2`
- `nino_cordova_3`

### 💾 Volúmenes (Volumes)

Todos los contenedores comparten un único volumen llamado `nino_cordova_volumen`, montado en la ruta `/data` dentro de cada contenedor. Esta configuración permite que los 4 contenedores tengan acceso de lectura y escritura a los mismos archivos, a pesar del aislamiento a nivel de red (como en el caso del Container 4).

## �️ Requisitos Previos

- [Docker](https://docs.docker.com/get-docker/) instalado.
- [Docker Compose](https://docs.docker.com/compose/install/) instalado.

## ⚙️ Instrucciones de Uso

1. **Clonar o descargar** este repositorio en tu máquina local.
2. Navega al directorio del proyecto (donde se encuentra el `docker-compose.yml`):

   ```bash
   cd Caso1
   ```

3. **Levantar los servicios** en segundo plano (detached mode):

   ```bash
   docker-compose up -d
   ```

4. **Verificar el estado** de los contenedores:

   ```bash
   docker-compose ps
   ```

5. **Comprobar la creación de archivos** en el volumen compartido. Entrar en cualquiera de los contenedores de la siguiente forma y listar `/data` para verificar que todos los archivos `.txt` son accesibles:

   ```bash
   docker exec -it nino_cordova_container_1 sh -c "ls -la /data"
   ```

6. **Detener y eliminar los servicios**, redes y volúmenes creados:

   ```bash
   docker-compose down -v
   ```

---

## 📤 Cómo Subir este Proyecto a GitHub

Sigue estos pasos para inicializar un repositorio Git local y subir tu código (el `docker-compose.yml` y este `README.md`) a un repositorio en GitHub de manera profesional.

### Paso 1: Crear un nuevo repositorio en GitHub

1. Entra a [GitHub](https://github.com/) e inicia sesión en tu cuenta.
2. Haz clic en el botón **"New"** (Nuevo) o ve a `https://github.com/new`.
3. Ingresa un nombre para el repositorio (ejemplo: `examen-docker-caso1`).
4. Déjalo como Público o Privado y **no marques** la opción de agregar un README, `.gitignore` o licencia (ya que lo enviaremos desde el repositorio local).
5. Haz clic en **"Create repository"**.

### Paso 2: Inicializar el repositorio local

Abre una terminal o consola de comandos (`Git Bash`, `PowerShell`, `cmd` o la terminal de tu IDE), navega hasta el directorio del proyecto y ejecuta:

```bash
# Inicializa el directorio como un repositorio Git si aún no lo has hecho
git init

# Agrega todos los archivos del proyecto al "Staging Area"
git add .

# Haz el primer commit con un mensaje descriptivo
git commit -m "feat: initial commit for Docker Caso 1 configuration"
```

### Paso 3: Conectar el repositorio local con GitHub y subir los cambios

Asegúrate de cambiar `TU_USUARIO` y `TU_REPOSITORIO` por los valores reales que te proporcionó GitHub en el Paso 1.

```bash
# Renombra la rama principal a 'main' (el estándar actual)
git branch -M main

# Configura la URL del repositorio remoto
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git

# Empuja los cambios locales al repositorio en GitHub
git push -u origin main
```

¡Listo! Si actualizas la página del repositorio en tu navegador, ya deberías ver tu código subido.
