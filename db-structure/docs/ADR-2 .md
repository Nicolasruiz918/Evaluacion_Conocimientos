
## ADR-002: Diseñar manejo de roles con permisos diferenciados para fortalecer seguridad y trazabilidad

### Título
Implementación de Row Level Security (RLS) para control de acceso granular por dominio funcional

### Contexto
El modelo actual dentro del dominio de Seguridad incluye las tablas:
- `security_role`: Roles de seguridad (ADMIN, VENTAS, MANTENIMIENTO, etc.)
- `security_permission`: Permisos específicos
- `user_role`: Asignación de roles a usuarios
- `role_permission`: Asignación de permisos a roles

Este esquema permite control de acceso a nivel de **tabla o columna**, pero no a nivel de **fila**.

### Problema
1. **Falta de segregación por dominio**: Un usuario de ventas podría acceder a datos de mantenimiento
2. **Falta de RLS**: Un usuario puede ver filas que no le corresponden (ej: reservas de otras oficinas)
3. **Riesgo de elusión**: La seguridad depende solo de la aplicación, no de la base de datos
4. **Auditoría limitada**: No se puede rastrear quién accedió a qué fila específica

### Decisión
Se decide implementar **RLS (Row Level Security)** nativo de PostgreSQL, con las siguientes políticas:

**Políticas por dominio funcional**

| Dominio | Rol permitido | Política RLS |
|---------|---------------|--------------|
| Ventas y reservas | `rol_ventas` | Solo puede ver reservas de su oficina |
| Clientes y fidelización | `rol_cliente` | Solo puede ver sus propios datos |
| Notificaciones | `rol_notificaciones` | Solo puede ver y gestionar notificaciones de su dominio |
| Facturación | `rol_finanzas` | Solo puede ver facturas de su región |
| Seguridad | `rol_admin` | Puede ver todo (sin restricciones) |

**Ejemplo de política RLS para notificaciones**
```sql
-- Habilitar RLS en la tabla notification
ALTER TABLE notification ENABLE ROW LEVEL SECURITY;

-- Política para rol_notificaciones
CREATE POLICY notification_notificaciones_policy ON notification
    FOR ALL
    TO rol_notificaciones
    USING (true)
    WITH CHECK (true);

-- Política para rol_cliente (solo sus propias notificaciones)
CREATE POLICY notification_cliente_policy ON notification
    FOR SELECT
    TO rol_cliente
    USING (recipient_email = current_setting('app.current_user_email'));
```

**Roles a crear**
```sql
CREATE ROLE rol_admin;
CREATE ROLE rol_ventas;
CREATE ROLE rol_cliente;
CREATE ROLE rol_notificaciones;
CREATE ROLE rol_finanzas;
CREATE ROLE rol_mantenimiento;

GRANT SELECT, INSERT, UPDATE ON notification TO rol_notificaciones;
GRANT SELECT ON notification TO rol_cliente;
GRANT SELECT, INSERT, UPDATE ON reservation TO rol_ventas;
GRANT SELECT ON customer TO rol_cliente;
```

### Justificación técnica

| Criterio | Justificación |
|----------|---------------|
| **Defense in depth** | La seguridad no depende solo de la aplicación |
| **RLS es nativo** | PostgreSQL tiene RLS incorporado desde versión 9.5 |
| **Granularidad fina** | Permite control a nivel de fila |
| **Rendimiento** | Las políticas RLS se integran con índices |
| **Auditoría** | Se puede habilitar logging de accesos a filas |
| **Centralización** | La lógica de seguridad está en la BD |

### Consecuencias o impacto esperado

| Impacto | Tipo | Descripción |
|---------|------|-------------|
| **Seguridad robusta** | Positivo | Defense in depth, control granular por fila |
| **Segregación por dominio** | Positivo | Cada rol solo ve lo que debe ver |
| **Trazabilidad mejorada** | Positivo | Se puede auditar quién accedió a qué fila |
| **Configuración compleja** | Negativo | Curva de aprendizaje de RLS |
| **Mantenimiento de políticas** | Negativo | Cada nueva tabla requiere sus políticas |
| **Pruebas adicionales** | Negativo | Se requieren pruebas específicas de RLS |

---