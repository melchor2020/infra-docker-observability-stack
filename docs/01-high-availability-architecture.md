# English:
# High-Availability (HA) Cluster Architecture Without a Single Point of Failure

**Author:** Melchor Armando Morales García  
**Context:** Mission-critical infrastructure, DevOps / SRE, and 24/7 operations  
**Focus:** N+1 redundancy, network segmentation, and verified recovery

## Objective

Guarantee operational availability **> 99.9%** for mission-critical services (financial systems, telecommunications, and 24/7 operations), minimizing the blast radius of hardware, network, or software failures.

## Core Principles

1. **N+1 redundancy at every layer:** Load balancers (Nginx/HAProxy + Keepalived), application nodes, and database replicas with no dependency on a single host.
2. **Plane separation:** Management, data/replication, and public/DMZ traffic isolated via VLANs and perimeter firewalls.
3. **Automated health checks:** Sub-minute detection of degraded nodes and automatic failover to healthy replicas.
4. **Defined RTO / RPO:** Verified incremental backups with periodic restore drills and clear recovery objectives.

## Contingency Flow Summary

- **Detection:** Health probes and latency/error metrics identify degradation.
- **Isolation:** The load balancer removes the affected node from the active pool.
- **Recovery:** Replica promotion or reintegration after clean validation.
- **Closure:** Root Cause Analysis (RCA) and threshold or automation tuning.


# Español:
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
