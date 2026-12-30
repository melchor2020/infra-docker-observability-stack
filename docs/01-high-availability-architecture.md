# Diseño de un Clúster de Alta Disponibilidad (HA) sin Punto Único de Falla

**Autor:** Melchor Armando Morales García  
**Contexto:** Infraestructura crítica, DevOps / SRE y operación 24/7  
**Enfoque:** Redundancia N+1, segmentación de red y recuperación verificada

## Objetivo

Garantizar disponibilidad operativa **> 99.9%** en servicios críticos (financieros, telecomunicaciones y operación 24/7), minimizando el impacto de fallos de hardware, red o software.

## Principios aplicados

1. **Redundancia N+1 en cada capa:** Balanceadores de carga (Nginx/HAProxy + Keepalived), nodos de aplicación y réplicas de base de datos sin dependencia de un único host.
2. **Separación de planos:** Red de administración, red de datos/replicación y red pública/DMZ aisladas mediante VLANs y firewalls perimetrales.
3. **Health Checks automáticos:** Detección en segundos de nodos degradados y *failover* automático hacia réplicas sanas.
4. **RTO / RPO definidos:** Respaldos incrementales verificados con pruebas periódicas de restauración y objetivos claros de recuperación.

## Flujo de contingencia resumido

- **Detección:** Sondas de salud y métricas de latencia/errores identifican degradación.
- **Aislamiento:** El balanceador retira el nodo afectado del pool activo.
- **Recuperación:** Promoción de réplica o reintegración tras validación limpia.
- **Cierre:** Registro de causa raíz (*RCA*) y ajuste de umbrales o automatización.
