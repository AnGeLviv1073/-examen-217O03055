# Examen práctico - Segunda Unidad

## Información del estudiante

- Autor: Angel Javier Tiburcio Viveros
- Matrícula: 217O03055
- Materia: Herramientas de Software en la Nube

## Objetivo del proyecto

Implementar una aplicación web mediante contenedores Docker,
administrar sus versiones utilizando Git y GitHub, y demostrar
la recuperación de servicios mediante Docker Compose.

## Imagen utilizada

La aplicación utiliza una imagen personalizada basada en Nginx.

Nombre de la imagen: examen:217O03055

Imagen base: nginx:alpine

## Servicios y puertos

| Servicio | Puerto | Dirección |
|----------|--------|-----------|
| web1 | 8081 | http://localhost:8081 |
| web2 | 8082 | http://localhost:8082 |
| web3 | 8083 | http://localhost:8083 |

## Construcción de la imagen

```bash
docker build -t examen:217O03055 .
```

## Levantar los servicios

```bash
docker compose up -d
```

## Verificar los servicios

```bash
docker compose ps
```

## Recuperar el segundo servicio

```bash
docker rm -f examen_web2
docker compose up -d web2
```

## Herramientas utilizadas

- Docker Desktop
- Docker Compose
- Git
- GitHub
- Visual Studio Code

## Visualización

Para el análisis de datos se utilizó Microsoft Power BI Desktop,
herramienta perteneciente al ecosistema de Microsoft Power Platform.

El dashboard analiza las ventas, clientes y pedidos correspondientes
al periodo de enero a junio.

### Indicadores obtenidos

- Ventas totales: $958,000.
- Promedio mensual de pedidos: 671.67.
- Mes con mayores ventas: junio, con $210,000.

### Archivos de visualización

- visualizacion/ventas.csv
- visualizacion/dashboard.pbix
- visualizacion/dashboard.pdf

El dashboard incluye una gráfica de líneas de ventas por mes
y una gráfica de barras de clientes por mes.
