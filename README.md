# Formulario de Contacto

## Descripción
Aplicación web simple de formulario de contacto, desarrollada con HTML y CSS (con un poco de JavaScript inline para la validación y el mensaje de confirmación).

Incluye:
- Formulario con nombre, email, asunto y mensaje.
- Contador de caracteres en el campo de mensaje.
- Mensaje de confirmación al enviar.
- Estilos con estados de foco y diseño centrado en tarjeta.

## Tecnologías utilizadas
- HTML5
- CSS3
- JavaScript (validación básica del formulario)
- Docker + Nginx

## Pasos para ejecutar la aplicación

### Localmente (sin Docker)
Abrir el archivo `index.html` directamente en el navegador.

### Con Docker
```bash
docker build -t inuss524/formulario-contacto:1.0 .
docker run -p 8080:80 inuss524/formulario-contacto:1.0
```
Luego abrir: http://localhost:8080

### Usando la imagen publicada en Docker Hub
```bash
docker pull inuss524/formulario-contacto:1.0
docker run -p 8080:80 inuss524/formulario-contacto:1.0
```

## Comandos utilizados para construir y publicar la imagen
```bash
docker build -t inuss524/formulario-contacto:1.0 .
docker login
docker push inuss524/formulario-contacto:1.0
```

## Enlaces
- **Repositorio en GitHub:** https://github.com/Iara524/Trabajo-Pr-ctico-N-1-Git-y-Docker-recuperatorio
- **Imagen en Docker Hub:** https://hub.docker.com/r/inuss524/formulario-contacto