
## ADR-004: Definir estrategia de versionamiento del repositorio con ramas develop, qa y main

### Título
Estrategia de versionamiento del repositorio con ramas develop, qa y main (Git Flow simplificado)

### Contexto
El equipo está compuesto por múltiples desarrolladores que trabajan en paralelo sobre diferentes dominios funcionales (Geografía, Seguridad, Notificaciones, etc.) y diferentes historias de usuario.

### Problema
Sin una estrategia clara de ramas, se pueden producir:

| Problema | Descripción |
|----------|-------------|
| **Conflictos de fusión** | Múltiples desarrolladores modificando los mismos archivos |
| **Integración inestable** | Código no probado llega a producción |
| **Despliegues no autorizados** | Cualquier persona puede desplegar a producción |
| **Dificultad para rollbacks** | No se sabe cuál fue la última versión estable |
| **Sin trazabilidad de versiones** | No hay etiquetas que marquen versiones estables |

### Decisión
Se decide adoptar un **Git Flow simplificado** con tres ramas principales y ramas de feature:

**Ramas principales**

| Rama | Propósito | Protección | Fusión requerida |
|------|-----------|------------|------------------|
| `main` | Código en producción (estable y probado) | Requiere PR, tests pasando, 1 aprobación | Solo desde `qa` |
| `qa` | Código en pruebas de integración | Requiere PR desde `develop` | Solo desde `develop` |
| `develop` | Desarrollo activo (puede ser inestable) | Sin protección directa | Desde `feature/*` |

**Ramas de feature**

| Rama | Formato | Origen | Destino |
|------|---------|--------|---------|
| Feature | `feature/hu-XXX-descripcion` | `develop` | `develop` |
| Bugfix | `bugfix/YYY-descripcion` | `develop` | `develop` |
| Hotfix | `hotfix/ZZZ-descripcion` | `main` | `main` y `develop` |

**Flujo de trabajo**
```bash
# 1. Crear rama feature desde develop
git checkout develop
git pull origin develop
git checkout -b feature/hu-013-notificaciones

# 2. Desarrollar el nuevo dominio de notificaciones
git add 01_ddl/03_tables/13_notificaciones/
git commit -m "feat(notificaciones): crear tablas del dominio de notificaciones"

# 3. Subir rama y crear Pull Request a develop
git push origin feature/hu-013-notificaciones

# 4. Después de aprobación, fusionar a develop
git checkout develop
git merge feature/hu-013-notificaciones
git push origin develop

# 5. Fusionar develop a qa para pruebas de integración
git checkout qa
git merge develop
git push origin qa

# 6. Después de pruebas exitosas, fusionar qa a main
git checkout main
git merge qa
git tag -a v1.0.0 -m "Primera versión estable con dominio de notificaciones"
git push origin main --tags
```

**Hotfix (corrección urgente en producción)**
```bash
git checkout main
git checkout -b hotfix/corregir-notificaciones
git add .
git commit -m "hotfix: corregir error en envío de notificaciones"
git checkout main
git merge hotfix/corregir-notificaciones
git tag -a v1.0.1 -m "Hotfix: corrección en notificaciones"
git checkout develop
git merge hotfix/corregir-notificaciones
```

**Versionado semántico**
- `vX.Y.Z` donde:
  - X = major (cambios incompatibles, ej: nuevo dominio grande)
  - Y = minor (nueva funcionalidad compatible, ej: nueva tabla)
  - Z = patch (correcciones, ej: bugfix)

### Justificación técnica

| Criterio | Justificación |
|----------|---------------|
| **Aislamiento de cambios** | develop aísla cambios inestables de producción |
| **Pruebas de integración** | qa permite probar antes de producción |
| **Rollbacks simples** | Revertir main a una etiqueta anterior es inmediato |
| **Estándar industrial** | Git Flow es ampliamente conocido y documentado |
| **Soporte colaborativo** | Múltiples features pueden desarrollarse en paralelo |

### Consecuencias o impacto esperado

| Impacto | Tipo | Descripción |
|---------|------|-------------|
| **Calidad de código mejorada** | Positivo | Las pruebas en QA detectan errores antes de producción |
| **Despliegues controlados** | Positivo | Solo ciertas personas pueden fusionar a main |
| **Rollbacks inmediatos** | Positivo | Revertir a una versión anterior es rápido |
| **Trazabilidad de versiones** | Positivo | Las etiquetas permiten saber qué cambió en cada versión |
| **Disciplina requerida** | Negativo | El equipo debe seguir el flujo estrictamente |
| **Conflictos ocasionales** | Negativo | Múltiples features pueden generar conflictos |

---