
# PennylessTrack

## Descripción del proyecto

PennylessTrack es una aplicación de gestión de ingresos y gastos personales, desarrollada como parte del módulo de Puesta en Producción Segura del Curso de Especialización en Ciberseguridad.

El proyecto incorpora prácticas de desarrollo seguro, automatización de pruebas, integración continua y despliegue de aplicaciones.

## Tecnologías utilizadas

- Python 3.11: lenguaje de programación.
- FastAPI: desarrollo de la API.
- Uvicorn: servidor de aplicaciones.
- Pytest: ejecución de pruebas automatizadas.
- HTTPX: realización de peticiones HTTP en las pruebas.
- Docker: creación y ejecución de contenedores.
- Git y GitHub: control de versiones.
- GitHub Actions: automatización de procesos.
- Semgrep: análisis estático del código.
- Gitleaks: detección de secretos.
- Dependabot: gestión de actualizaciones de dependencias.

## Instalación y ejecución

### Clonar el repositorio

```bash
git clone https://github.com/Victorlhb/PennylessTrack.git
cd PennylessTrack
```

### Crear un entorno virtual

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Instalar las dependencias

```bash
pip install -r requirements.txt
```

### Ejecutar la aplicación

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

La documentación interactiva de la API está disponible en:

http://localhost:8000/docs

## Ejecución mediante Docker

Construir la imagen:

```bash
docker build -t pennylesstrack .
```

Ejecutar el contenedor:

```bash
docker run --rm -p 8000:8000 pennylesstrack
```

El contenedor incorpora un HEALTHCHECK para comprobar el estado de la aplicación mediante el endpoint `/health`.

## Ejecución de pruebas

Instalar las dependencias de desarrollo:

```bash
pip install -r requirements-dev.txt
```

Ejecutar las pruebas automatizadas:

```bash
python -m pytest
```

## Seguridad y puesta en producción

El proyecto incorpora las siguientes medidas:

- Protección de la rama principal.
- Revisión de cambios mediante Pull Requests.
- Análisis estático mediante Semgrep.
- Detección de secretos mediante Gitleaks.
- Gestión de dependencias mediante Dependabot.
- Automatización de pruebas mediante GitHub Actions.
- Firma de commits mediante GPG.
- Construcción y publicación de imágenes Docker.
- Despliegue mediante estrategia Blue-Green.

## Cómo contribuir

1. Crear una rama de trabajo.
2. Realizar las modificaciones necesarias.
3. Ejecutar las pruebas automatizadas.
4. Realizar un commit con los cambios.
5. Subir la rama al repositorio.
6. Crear una Pull Request.
7. Superar las validaciones antes de integrar los cambios.

## Licencia

Proyecto desarrollado con fines educativos. Actualmente no dispone de una licencia de distribución específica.
