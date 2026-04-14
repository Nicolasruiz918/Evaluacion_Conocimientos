#  Análisis de Dominios del Modelo de Base de Datos

##  Descripción General

Este documento presenta un análisis detallado del script `modelo_postgresql.sql`, identificando los **12 dominios funcionales** principales, sus entidades componentes y las relaciones entre ellos.

---

##  Resumen de Dominios

| # | Dominio | Descripción |
|---|---------|-------------|
| 1️| **Geografía y Datos de Referencia** | Base geográfica y direcciones |
| 2️ | **Aerolínea** | Información de las aerolíneas operadoras |
| 3️ | **Identidad** | Gestión de personas, documentos y contactos |
| 4️ | **Seguridad** | Control de acceso y autenticación |
| 5️ | **Clientes y Fidelización** | Gestión de clientes y millas |
| 6️ | **Aeropuerto** | Infraestructura aeroportuaria |
| 7️ | **Aeronaves** | Flota de aeronaves y mantenimiento |
| 8️ | **Operaciones de Vuelo** | Programación y ejecución de vuelos |
| 9️ | **Ventas y Reservas** | Proceso comercial de venta de tiquetes |
|10| **Abordaje** | Proceso de embarque de pasajeros |
| 1️1 | **Pagos** | Transacciones financieras y reembolsos |
| 1️2 | **Facturación** | Emisión de facturas e impuestos |

### Entidades por Dominio

** 1️ Geografía:** `time_zone` • `continent` • `country` • `state_province` • `city` • `district` • `address` • `currency`

** 2️ Aerolínea:** `airline`

** 3️ Identidad:** `person_type` • `document_type` • `contact_type` • `person` • `person_document` • `person_contact`

** 4️ Seguridad:** `user_status` • `security_role` • `security_permission` • `user_account` • `user_role` • `role_permission`

** 5️ Clientes:** `customer_category` • `benefit_type` • `loyalty_program` • `loyalty_tier` • `customer` • `loyalty_account` • `loyalty_account_tier` • `miles_transaction` • `customer_benefit`

** 6️ Aeropuerto:** `airport` • `terminal` • `boarding_gate` • `runway` • `airport_regulation`

** 7️ Aeronaves:** `aircraft_manufacturer` • `aircraft_model` • `cabin_class` • `aircraft` • `aircraft_cabin` • `aircraft_seat` • `maintenance_provider` • `maintenance_type` • `maintenance_event`

** 8️ Operaciones:** `flight_status` • `delay_reason_type` • `flight` • `flight_segment` • `flight_delay`

** 9️ Ventas:** `reservation_status` • `sale_channel` • `fare_class` • `fare` • `ticket_status` • `reservation` • `reservation_passenger` • `sale` • `ticket` • `ticket_segment` • `seat_assignment`

** 10 Abordaje:** `boarding_group` • `check_in_status` • `check_in` • `boarding_pass` • `boarding_validation`

** 1️1️ Pagos:** `payment_status` • `payment_method` • `payment` • `payment_transaction` • `refund`

** 1️2️ Facturación:** `tax` • `exchange_rate` • `invoice_status` • `invoice` • `invoice_line`



## Mapa de Relaciones Entre Dominios

```
                    ┌─────────────────┐
                    │    Geografía    │
                    │ (Dominio 1)     │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
              ▼              ▼              ▼
    ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
    │ Aerolínea   │  │  Identidad  │  │  Aeropuerto │
    │ (Dominio 2) │  │ (Dominio 3) │  │ (Dominio 6) │
    └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
           │                │                │
           │         ┌──────┴──────┐         │
           │         ▼             ▼         │
           │   ┌───────────┐  ┌───────────┐  │
           │   │ Seguridad │  │ Clientes  │  │
           │   │ (D4)      │  │ (D5)      │  │
           │   └───────────┘  └─────┬─────┘  │
           │                        │        │
           ▼                        ▼        ▼
    ┌─────────────┐          ┌─────────────────────┐
    │  Aeronaves  │          │ Operaciones de Vuelo │
    │ (Dominio 7) │◄─────────│    (Dominio 8)       │
    └──────┬──────┘          └──────────┬──────────┘
           │                            │
           │                            ▼
           │                   ┌─────────────────┐
           │                   │ Ventas/Reservas │
           │                   │   (Dominio 9)   │
           │                   └────────┬────────┘
           │                            │
           │              ┌─────────────┼─────────────┐
           │              │             │             │
           │              ▼             ▼             ▼
           │         ┌─────────┐  ┌─────────┐  ┌─────────────┐
           │         │ Abordaje│  │  Pagos  │  │ Facturación │
           │         │ (D10)   │  │ (D11)   │  │  (Dominio12)│
           │         └─────────┘  └─────────┘  └─────────────┘
           │
           └────────────────────────────────────────────────┘
```

---

## Conclusión del análisis

El script `modelo_postgresql.sql` presenta una arquitectura de base de datos **madura y bien estructurada**, con:

1. **12 dominios funcionales claramente separados** mediante comentarios y organización lógica
2. **Uso consistente de UUID** como tipo de clave primaria
3. **Integridad referencial completa** con claves foráneas bien definidas
4. **Restricciones CHECK** para validación de datos a nivel de base de datos
5. **Índices estratégicos** para consultas frecuentes
6. **Normalización 3FN** (evita dependencias transitivas, ej: `loyalty_account_tier`)
7. **Auditoría básica** con campos `created_at` y `updated_at`

**Fortalezas identificadas:**

- Soporte para vuelos con escalas (`ticket_segment` como tabla puente)
- Historial de niveles de lealtad (`loyalty_account_tier` evita dependencia transitiva)
- Trazabilidad de asignaciones de roles (`assigned_by_user_id`)
- Jerarquía geográfica completa (6 niveles)
- Separación clara entre `fare_class` (clase tarifaria) y `cabin_class` (tipo de cabina)

**Oportunidades de mejora (ADR-001):**

- Ampliar dominio de mantenimiento con trazabilidad de partes.
