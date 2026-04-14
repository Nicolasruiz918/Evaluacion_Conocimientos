

## ADR-003: Implementar Liquibase para administrar el versionamiento del DDL

### Título
Implementación de Liquibase como herramienta de migración y versionamiento de base de datos

### Contexto
Actualmente el modelo se entrega como un script SQL monolítico (`modelo_postgresql.sql`). El equipo de desarrollo trabaja en paralelo sobre diferentes dominios funcionales, y cada desarrollador puede modificar la estructura de la base de datos.

### Problema
La falta de versionamiento del DDL genera múltiples problemas:

| Problema | Descripción |
|----------|-------------|
| **Sin historial de cambios** | No se sabe qué cambios se han aplicado en cada entorno |
| **Sin rollback** | No es posible revertir cambios de forma controlada |
| **Conflictos entre entornos** | Desarrollo, QA y producción pueden tener esquemas diferentes |
| **Colaboración difícil** | Dos desarrolladores pueden modificar la misma tabla sin coordinación |
| **Sin auditoría** | No hay registro de quién hizo qué cambio y cuándo |
| **Despliegues manuales** | Cada cambio requiere ejecutar SQL manualmente en cada entorno |

### Decisión
Se decide implementar **Liquibase** como herramienta de migración de base de datos, con la siguiente estructura:

**Estructura de archivos Liquibase**
```
changelog-master.yaml
liquibase.properties
01_ddl/
├── 00_extensions/
├── 01_schemas/
├── 02_types/
├── 03_tables/
│   ├── 01_geografia/
│   ├── 02_aerolinea/
│   ├── 03_identidad/
│   ├── 04_seguridad/
│   ├── 05_clientes_fidelizacion/
│   ├── 06_aeropuerto/
│   ├── 07_aeronaves/
│   ├── 08_operaciones_vuelo/
│   ├── 09_ventas_reservas/
│   ├── 10_abordaje/
│   ├── 11_pagos/
│   ├── 12_facturacion/
│   └── 13_notificaciones/
└── 09_indexes/
```

**Archivo `changelog-master.yaml`**
```yaml
databaseChangeLog:
  - includeAll:
      path: 01_ddl/00_extensions/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/01_schemas/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/02_types/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/01_geografia/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/02_aerolinea/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/03_identidad/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/04_seguridad/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/05_clientes_fidelizacion/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/06_aeropuerto/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/07_aeronaves/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/08_operaciones_vuelo/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/09_ventas_reservas/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/10_abordaje/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/11_pagos/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/12_facturacion/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/03_tables/13_notificaciones/
      relativeToChangelogFile: true
  - includeAll:
      path: 01_ddl/09_indexes/
      relativeToChangelogFile: true
```

**Formato de archivos SQL con cambioset**
```sql
-- liquibase formatted sql

-- changeset notificaciones:1.1 author:aprendiz
CREATE TABLE notification_type (
    notification_type_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    type_code varchar(30) NOT NULL,
    type_name varchar(100) NOT NULL,
    type_description text,
    requires_confirmation boolean NOT NULL DEFAULT false,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now()
);

-- changeset notificaciones:1.2 author:aprendiz
COMMENT ON TABLE notification_type IS 'Tipos de notificación del sistema';
```

### Justificación técnica

| Criterio | Justificación |
|----------|---------------|
| **Versionamiento explícito** | Cada cambio tiene un ID, autor y fecha |
| **Rollback controlado** | Permite revertir cambios específicos |
| **Integración CI/CD** | Se puede ejecutar en pipelines automatizados |
| **Soporte multi-entorno** | Mismo script para dev, qa, prod |
| **Trazabilidad** | Tabla `DATABASECHANGELOG` registra todos los cambios |
| **Madurez** | Herramienta estable y ampliamente adoptada |

### Consecuencias o impacto esperado

| Impacto | Tipo | Descripción |
|---------|------|-------------|
| **Control total del DDL** | Positivo | Todos los cambios quedan versionados |
| **Migraciones automatizadas** | Positivo | Integración con CI/CD |
| **Trazabilidad de cambios** | Positivo | Tabla de auditoría de migraciones |
| **Rollbacks controlados** | Positivo | Se puede revertir cualquier cambio |
| **Curva de aprendizaje** | Negativo | El equipo debe aprender Liquibase |
| **Mantenimiento de archivos** | Negativo | Muchos archivos pequeños por gestionar |
| **Conflictos en cambioset IDs** | Negativo | Dos desarrolladores pueden usar el mismo ID |

---
