# Docker Compose Files

Archivos `docker-compose.yml` listos para levantar servicios de desarrollo local: bases de datos, mensajería, caché, búsqueda y almacenamiento.

## Servicios

| Carpeta | Servicio | Puertos | Extras |
|---|---|---|---|
| `azurite/` | Azurite (emulador de Azure Storage) | 10000 (Blob), 10001 (Queue), 10002 (Table) | — |
| `elasticsearch/` | Elasticsearch 8.4.3 (un solo nodo, sin seguridad) | 9200 | Kibana en 5601 |
| `mongodb/` | MongoDB | 27017 | mongo-express (comentado) |
| `mysql/` | MySQL | 3306 | phpMyAdmin en 8080 |
| `postgres/` | PostgreSQL (alpine) | 5432 | pgAdmin 4 en 5555 |
| `rabbitmq/` | RabbitMQ con panel de administración | 5672 (AMQP), 15672 (web) | — |
| `redisdb/` | Redis | 6379 | — |
| `sqlserver/` | SQL Server | 1433 | — |
| `myapp/` | Ejemplo: API (`emmanuelcaamal/moviesapi`) + MongoDB | 5000 (API), 27017 | Volumen nombrado |

## Ramas por sistema operativo

La diferencia entre ramas está en las rutas de los volúmenes y en algunos ajustes de cada plataforma:

| Rama | Sistema | Volúmenes |
|---|---|---|
| `main` | Windows | `c:/database/...` |
| `linux-version` | Linux | `~/.databases/...` |
| `macos-version` | macOS | `~/.databases/...`, además `platform: linux/amd64` para SQL Server en Apple Silicon |

Cambia a la rama de tu sistema antes de levantar los servicios:

```bash
git checkout macos-version
```

En Linux y macOS, los contenedores necesitan permisos sobre la carpeta de datos:

```bash
sudo chgrp -R 0 ~/.databases
sudo chmod -R g=u ~/.databases
```

## Uso

Entra a la carpeta del servicio y levántalo:

```bash
cd postgres
docker compose up -d
```

Detenerlo:

```bash
docker compose down
```

Ver logs:

```bash
docker compose logs -f
```

## Notas

- **Credenciales**: los usuarios y contraseñas están en el `environment` de cada `docker-compose.yml`. Son solo para desarrollo local; no uses estos archivos en producción.
- **phpMyAdmin / pgAdmin**: para conectarte, usa el nombre del servicio o contenedor como servidor (por ejemplo `mysql` o `postgres-server`), no `localhost`.
- Algunos archivos traen comentarios con comandos útiles al final. Por ejemplo, `rabbitmq/` explica cómo crear usuarios y `redisdb/` cómo usar `redis-cli`.
