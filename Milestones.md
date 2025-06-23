# Milestones

## v1.0.0 - Lanzamiento inicial del backend de chequeras
**Estado:** open

**Descripción:** # v1.0.0 - Lanzamiento inicial del backend de chequeras

## Objetivo
Completar la implementación inicial del backend para la gestión de chequeras de la Universidad de Mendoza, estableciendo una base sólida para el sistema de tesorería.

## Contexto del proyecto
- **Versión actual**: 0.0.1-SNAPSHOT
- **Framework**: Spring Boot 3.5.0 con Spring Cloud 2025.0.0
- **Java**: 21
- **Arquitectura**: Microservicios con Eureka Service Discovery

## Funcionalidades implementadas (verificables)
- ✅ Autenticación de usuarios mediante Google Mail
- ✅ Consulta de estado de chequeras por persona y facultad
- ✅ Gestión de usuarios asociados a chequeras
- ✅ Configuración de CORS diferenciada por ambiente
- ✅ Rate limiting con Resilience4j
- ✅ Documentación API con SpringDoc OpenAPI
- ✅ Monitoreo con Actuator y métricas Prometheus
- ✅ Integración con Eureka Service Discovery

## Endpoints disponibles
- `GET /api/chequera/backend/auth/verify/{googleMail}`
- `GET /api/chequera/backend/chequera/status/{personaId}/facultad/{facultadId}`
- `GET /api/chequera/backend/usuarioChequeraFacultad/user/{userId}`

## Criterios de completitud
- [ ] Pruebas unitarias completas para todos los endpoints
- [ ] Pruebas de integración con servicios externos
- [ ] Documentación de API completa y actualizada
- [ ] Configuración de producción validada
- [ ] Monitoreo y alertas configurados
- [ ] Seguridad y autenticación validados
- [ ] Performance testing completado
- [ ] Documentación de despliegue actualizada

## Entregables
- Código fuente estable y documentado
- Documentación técnica completa
- Configuración de despliegue para producción
- Guías de usuario y administración
- Métricas y monitoreo operacional

## Fecha objetivo
*Por definir según prioridades del equipo*

## Notas técnicas
- Puerto por defecto: 8121
- Base de datos: H2 en desarrollo, configurar para producción
- Service discovery: Eureka
- Cache: Caffeine
- Circuit breaker: Resilience4j

---

