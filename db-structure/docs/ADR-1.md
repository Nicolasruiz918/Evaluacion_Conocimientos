
## ADR-001: Ampliar un nuevo dominio funcional relacionado con el sistema existente

### Título
Creación del nuevo dominio de **Gestión de Notificaciones (Notification Management)**

### Contexto
El modelo actual cubre dominios transaccionales como Ventas, Pagos, Facturación y Operaciones de vuelo. Sin embargo, **no existe ningún dominio que gestione las notificaciones** que el sistema debe enviar a los clientes, usuarios o tripulación.

En una aerolínea real, se generan múltiples eventos que requieren notificaciones:
- Confirmación de reserva
- Cambio de horario de vuelo
- Check-in exitoso
- Pase de abordar generado
- Retraso o cancelación de vuelo
- Asignación de asiento
- Millas acreditadas o expiradas
- Factura emitida
- Pago recibido o rechazado

### Problema
El sistema actual no permite:
1. Registrar notificaciones enviadas a cada destinatario
2. Gestionar diferentes canales de notificación (email, SMS, push, WhatsApp)
3. Controlar el estado de entrega de cada notificación
4. Reintentar notificaciones fallidas
5. Trazar qué notificaciones ha recibido cada cliente o usuario
6. Cumplir con normativas de auditoría sobre comunicaciones con clientes

Esto representa:
- **Riesgo operacional**: No se sabe si el cliente recibió información crítica sobre su vuelo
- **Riesgo legal**: No se puede demostrar que se notificó un cambio o cancelación
- **Mala experiencia de usuario**: El cliente no recibe confirmaciones ni alertas
- **Sin trazabilidad**: No hay historial de comunicaciones con el cliente

### Decisión
Se decide **crear un nuevo dominio funcional: GESTIÓN DE NOTIFICACIONES (NOTIFICATION MANAGEMENT)** con las siguientes tablas:
```


**Tabla 1: `notification_type` (Tipos de notificación)**
```sql
CREATE TABLE notification_type (
    notification_type_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    type_code varchar(30) NOT NULL,
    type_name varchar(100) NOT NULL,
    type_description text,
    requires_confirmation boolean NOT NULL DEFAULT false,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT uq_notification_type_code UNIQUE (type_code),
    CONSTRAINT uq_notification_type_name UNIQUE (type_name)
);
```

**Tabla 2: `notification_channel` (Canales de envío)**
```sql
CREATE TABLE notification_channel (
    notification_channel_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    channel_code varchar(20) NOT NULL,
    channel_name varchar(50) NOT NULL,
    max_retries integer NOT NULL DEFAULT 3,
    retry_delay_seconds integer NOT NULL DEFAULT 300,
    is_active boolean NOT NULL DEFAULT true,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT uq_notification_channel_code UNIQUE (channel_code),
    CONSTRAINT uq_notification_channel_name UNIQUE (channel_name),
    CONSTRAINT ck_channel_max_retries CHECK (max_retries >= 0),
    CONSTRAINT ck_channel_retry_delay CHECK (retry_delay_seconds >= 0)
);
```

**Tabla 3: `notification_template` (Plantillas de notificación)**
```sql
CREATE TABLE notification_template (
    notification_template_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_type_id uuid NOT NULL REFERENCES notification_type(notification_type_id),
    notification_channel_id uuid NOT NULL REFERENCES notification_channel(notification_channel_id),
    template_code varchar(50) NOT NULL,
    subject_template varchar(200),
    body_template text NOT NULL,
    language_code varchar(5) NOT NULL DEFAULT 'es',
    is_active boolean NOT NULL DEFAULT true,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT uq_notification_template UNIQUE (notification_type_id, notification_channel_id, language_code),
    CONSTRAINT uq_template_code UNIQUE (template_code)
);
```

**Tabla 4: `notification` (Notificación enviada)**
```sql
CREATE TABLE notification (
    notification_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_template_id uuid NOT NULL REFERENCES notification_template(notification_template_id),
    recipient_email varchar(200),
    recipient_phone varchar(20),
    recipient_push_token varchar(255),
    notification_subject varchar(200),
    notification_body text NOT NULL,
    status_code varchar(20) NOT NULL,
    sent_at timestamptz,
    delivered_at timestamptz,
    read_at timestamptz,
    error_message text,
    retry_count integer NOT NULL DEFAULT 0,
    external_reference_id varchar(100),
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT ck_notification_status CHECK (status_code IN ('PENDING', 'SENT', 'DELIVERED', 'READ', 'FAILED', 'CANCELLED')),
    CONSTRAINT ck_notification_retry CHECK (retry_count >= 0)
);

CREATE INDEX idx_notification_status ON notification(status_code);
CREATE INDEX idx_notification_recipient_email ON notification(recipient_email);
CREATE INDEX idx_notification_created_at ON notification(created_at);
```

**Tabla 5: `notification_attachment` (Archivos adjuntos)**
```sql
CREATE TABLE notification_attachment (
    notification_attachment_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    notification_id uuid NOT NULL REFERENCES notification(notification_id),
    attachment_url varchar(500) NOT NULL,
    attachment_name varchar(150) NOT NULL,
    file_size_bytes integer,
    mime_type varchar(50),
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now()
);
```

**Tabla 6: `customer_notification_preference` (Preferencias del cliente)**
```sql
CREATE TABLE customer_notification_preference (
    customer_notification_preference_id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id uuid NOT NULL REFERENCES customer(customer_id),
    notification_type_id uuid NOT NULL REFERENCES notification_type(notification_type_id),
    notification_channel_id uuid NOT NULL REFERENCES notification_channel(notification_channel_id),
    is_enabled boolean NOT NULL DEFAULT true,
    created_at timestamptz NOT NULL DEFAULT now(),
    updated_at timestamptz NOT NULL DEFAULT now(),
    CONSTRAINT uq_customer_notification_pref UNIQUE (customer_id, notification_type_id, notification_channel_id)
);
```

### Justificación técnica

| Criterio | Justificación |
|----------|---------------|
| **Nuevo dominio independiente** | No modifica tablas existentes, solo las referencia |
| **Relación con dominios existentes** | Se relaciona con `customer` (Clientes) y `reservation` (Ventas) |
| **Valor de negocio** | Permite comunicación con clientes y trazabilidad completa |
| **Cumplimiento legal** | Demuestra que las notificaciones fueron enviadas |
| **Experiencia de usuario** | Clientes informados en tiempo real |
| **Multi-canal** | Soporta email, SMS, push, WhatsApp |
| **Recuperación** | Reintentos automáticos para notificaciones fallidas |

### Consecuencias o impacto esperado

| Impacto | Tipo | Descripción |
|---------|------|-------------|
| **Nuevo dominio funcional** | Positivo | Gestión completa de notificaciones |
| **Trazabilidad de comunicaciones** | Positivo | Se sabe qué notificaciones recibió cada cliente |
| **Cumplimiento legal** | Positivo | Auditoría de notificaciones enviadas |
| **Mejor experiencia de usuario** | Positivo | Clientes informados en tiempo real |
| **Multi-canal** | Positivo | Soporta email, SMS, push, WhatsApp |
| **Mayor complejidad** | Negativo | 6 tablas nuevas |
| **Integración con servicios externos** | Negativo | Requiere integración con proveedores de email/SMS |
| **Volumen de datos** | Negativo | Cada notificación genera un registro |

---

