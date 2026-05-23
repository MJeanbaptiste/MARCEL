# Proyecto CI/CD Microservicio

## Descripción

Este proyecto implementa un pipeline CI/CD automatizado utilizando Docker, GitHub Actions, SonarQube, Snyk y Docker Compose.

El objetivo es automatizar completamente el ciclo de vida del microservicio, incluyendo pruebas, análisis de seguridad, construcción de contenedores y despliegue automático.

---

# Tecnologías utilizadas

- Docker
- Docker Compose
- GitHub Actions
- PyTest
- Dependabot
- SonarQube
- Snyk

---

# Pipeline CI/CD

El pipeline automatiza las siguientes etapas:

1. Clonación del repositorio
2. Instalación de dependencias
3. Ejecución de pruebas unitarias
4. Análisis de calidad con SonarQube
5. Escaneo de vulnerabilidades con Snyk
6. Construcción de imagen Docker
7. Despliegue automático con Docker Compose

---

# Ejecución de pruebas unitarias

Las pruebas unitarias se ejecutan automáticamente utilizando PyTest dentro del pipeline CI/CD.

Comando utilizado:

```bash
pytest
