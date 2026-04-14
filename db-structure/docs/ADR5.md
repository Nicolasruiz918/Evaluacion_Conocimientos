
## ADR-005: Proponer un ADR adicional de elección del aprendiz (Contenedorización)

### Título
Contenedorización de PostgreSQL y Liquibase para entorno local reproducible (Infrastructure as Code)

### Contexto
El proyecto requiere que los desarrolladores tengan un entorno de base de datos para ejecutar migraciones, probar cambios y validar datos. Actualmente, cada desarrollador instala PostgreSQL y Liquibase manualmente, con versiones diferentes.

### Problema
Las instalaciones manuales generan múltiples problemas:

| Problema | Descripción |
|----------|-------------|
| **Inconsistencia de versiones** | Diferentes versiones de PostgreSQL causan comportamientos distintos |
| **Dificultad para replicar bugs** | Un bug en QA no se reproduce en desarrollo |
| **Pérdida de tiempo** | Configurar PostgreSQL desde cero puede tomar horas |
| **"Funciona en mi máquina"** | Problema clásico de entornos diferentes |
| **Onboarding lento** | Nuevo desarrollador tarda días en configurar su entorno |
| **Sin integración CI/CD** | No hay forma estándar de ejecutar migraciones en pipelines |

### Decisión
Se decide implementar **contenedorización completa** usando Docker Compose, con dos servicios:

**Archivo `docker-compose.yml`**
```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: aerolinea_postgres
    environment:
      POSTGRES_DB: aerolinea
      POSTGRES_USER: admin
      POSTGRES_PASSWORD: admin123
      POSTGRES_INITDB_ARGS: "--encoding=UTF8"
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./01_ddl:/docker-entrypoint-initdb.d/01_ddl
      - ./02_dml:/docker-entrypoint-initdb.d/02_dml
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U admin -d aerolinea"]
      interval: 10s
      timeout: 5s
      retries: 5
    restart: unless-stopped

  liquibase:
    image: liquibase/liquibase:4.25
    container_name: aerolinea_liquibase
    depends_on:
      postgres:
        condition: service_healthy
    volumes:
      - ./:/liquibase/changelog
    environment:
      LIQUIBASE_COMMAND_USERNAME: admin
      LIQUIBASE_COMMAND_PASSWORD: admin123
      LIQUIBASE_COMMAND_URL: jdbc:postgresql://postgres:5432/aerolinea
    command: ["--defaultsFile=/liquibase/changelog/liquibase.properties", "update"]

volumes:
  postgres_data:
```

**Archivo `liquibase.properties`**
```properties
changeLogFile=/liquibase/changelog/changelog-master.yaml
url=jdbc:postgresql://postgres:5432/aerolinea
username=admin
password=admin123
driver=org.postgresql.Driver
logLevel=INFO
```

**Comandos de uso diario**
```bash
# Levantar entorno completo
docker-compose up -d

# Ver logs de Liquibase
docker-compose logs liquibase

# Ejecutar migración manualmente
docker-compose run --rm liquibase update

# Rollback de un cambio
docker-compose run --rm liquibase rollbackCount 1

# Conectarse a PostgreSQL
docker exec -it aerolinea_postgres psql -U admin -d aerolinea

# Verificar estado de las tablas del nuevo dominio
docker exec -it aerolinea_postgres psql -U admin -d aerolinea -c "\dt notification*"

# Reset completo (eliminar datos)
docker-compose down -v
```

### Justificación técnica

| Criterio | Justificación |
|----------|---------------|
| **Reproducibilidad** | Mismo entorno en todas las máquinas (dev, qa, prod) |
| **Aislamiento** | No contamina el sistema operativo del desarrollador |
| **Portabilidad** | Funciona en Windows, macOS y Linux por igual |
| **Integración CI/CD** | Se puede ejecutar en GitHub Actions, GitLab CI, Jenkins |
| **Onboarding rápido** | Nuevo desarrollador: solo `docker-compose up -d` |
| **Infrastructure as Code** | El entorno está definido en archivos versionados |

### Consecuencias o impacto esperado

| Impacto | Tipo | Descripción |
|---------|------|-------------|
| **Reproducibilidad total** | Positivo | Mismo entorno en todas las máquinas |
| **Onboarding rápido** | Positivo | Nuevo desarrollador listo en minutos |
| **Aislamiento** | Positivo | No contamina el sistema operativo |
| **Portabilidad** | Positivo | Funciona en cualquier SO con Docker |
| **Integración CI/CD** | Positivo | Fácil de automatizar en pipelines |
| **Requiere Docker** | Negativo | Docker debe estar instalado |
| **Curva de aprendizaje** | Negativo | Desarrolladores deben aprender Docker básico |
| **Consumo de recursos** | Negativo | Docker consume RAM y CPU |

---

## Resumen de los cinco ADR

| ADR | Título | Decisión principal |
|-----|--------|-------------------|
| ADR-001 | Nuevo dominio de Notificaciones | Crear 6 tablas para gestionar notificaciones multi-canal |
| ADR-002 | RLS para permisos por dominio | Implementar Row Level Security en PostgreSQL |
| ADR-003 | Liquibase para versionamiento del DDL | Usar Liquibase con changelogs por dominio funcional |
| ADR-004 | Git Flow con develop/qa/main | Ramas `develop`, `qa`, `main` con PR y protecciones |
| ADR-005 | Contenedorización de PostgreSQL y Liquibase | Docker Compose para entorno reproducible |
```

