# Práctica 3 SOD – Frontend y despliegue

Este repositorio contiene el frontend (Apache) y el `docker-compose.yml` que despliega toda la aplicación.

## Repositorios de los microservicios
- https://github.com/oscarmarcoalbertos-coder/acquisition-service
- https://github.com/oscarmarcoalbertos-coder/prediction-service
- https://github.com/oscarmarcoalbertos-coder/orchestrator-service

## Cómo desplegarlo
1. Clonar este repositorio y, dentro de su carpeta, clonar los tres microservicios.
2. Copiar `.env.example` como `.env` y poner el token de KUNNA.
3. Ejecutar `docker compose up -d --build`.
4. Abrir `http://localhost` en el navegador.