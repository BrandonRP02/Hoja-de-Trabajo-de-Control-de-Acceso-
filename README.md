# Hoja de Trabajo de Control de Acceso

Esta hoja de trabajo contiene el análisis del incidente de nómina y la evaluación de los controles de acceso de la empresa, identificando los problemas existentes y recomendando mitigaciones de seguridad.

---

## Análisis del Incidente de Autorización y Autenticación

A continuación se detalla la información obtenida a partir de la revisión del **registro de eventos** (*Event log*) y el **directorio de empleados** (*Employee directory*).

| Categoría | Notas (Información del evento) | Problemas Identificados (Issues) | Recomendaciones (Mitigaciones) |
|---|---|---|---|
| **Autorización / Autenticación** | **¿Quién causó este incidente?** El evento fue ejecutado a través de la cuenta de usuario `Legal\Administrator`. | **Privilegios excesivos:** Al cruzar datos con el directorio, se evidencia que absolutamente todos los empleados, sin importar su rol, tienen autorización *Admin* en los recursos de la empresa. | **Control Técnico (Principio de Menor Privilegio):** Se debe eliminar el acceso de administrador a los empleados que no lo necesiten para sus funciones diarias. El acceso debe basarse en la *necesidad de saber*. |
| | **¿Cuándo ocurrió?** El 10/03/2023 a las 8:29:57 AM, creando un evento de nómina para `FAUX_BANK`. | **Cuentas inactivas no revocadas:** Existen exempleados (por ejemplo, con contratos que finalizaron en enero de 2020) que todavía tienen su estado habilitado y mantienen el nivel de acceso administrativo. | **Control Administrativo/Operativo:** Se requiere implementar de manera urgente un procedimiento estándar de desvinculación de personal (*offboarding*) para desactivar cuentas y revocar permisos de inmediato al finalizar un contrato laboral. |
| | **¿Qué dispositivo se utilizó?** Un equipo externo llamado `Up2-NoGud` con la dirección IP `152.207.255.255` (una IP que no corresponde a ningún empleado activo). | | |

---

## Detalles del Incidente

### Información del Evento

- **Cuenta utilizada:** `Legal\Administrator`
- **Fecha y hora:** 10/03/2023 — 8:29:57 AM
- **Acción realizada:** Creación de un evento de nómina para `FAUX_BANK`
- **Dispositivo:** `Up2-NoGud`
- **Dirección IP:** `152.207.255.255` (no corresponde a ningún empleado activo)

### Problemas Identificados

1. **Privilegios excesivos:** Todos los empleados, sin importar su rol, tienen autorización de *Administrador* en los recursos de la empresa.
2. **Cuentas inactivas no revocadas:** Exempleados con contratos finalizados (ej. enero de 2020) mantienen su estado habilitado con acceso administrativo.

### Recomendaciones

| Tipo de Control | Recomendación |
|---|---|
| **Técnico** (Principio de Menor Privilegio) | Eliminar el acceso de administrador a empleados que no lo necesiten. El acceso debe basarse en la *necesidad de saber*. |
| **Administrativo / Operativo** | Implementar un procedimiento estándar de desvinculación (*offboarding*) para desactivar cuentas y revocar permisos de inmediato al finalizar un contrato. |

---

## Conclusión

Al auditar la contabilidad del incidente, se descubrió que los controles de acceso actuales son **deficientes**. La combinación de cuentas inactivas con privilegios de administrador y la falta de segregación de funciones permitió que una cuenta comprometida u obsoleta originara un evento de nómina fraudulento.

> [!IMPORTANT]
> La aplicación de políticas de **menor privilegio** y la revisión periódica de **cuentas inactivas** mitigan el riesgo de incidentes futuros.
