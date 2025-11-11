# 1. Introduction

## 1.1 Purpose  
Plataforma UNINET es un sistema web de gestión académica que permite el registro de usuarios (estudiantes, profesores y administradores), gestión de cursos, inscripción automática, procesamiento de pagos para cursos de extensión, generación de reportes y envío de notificaciones automáticas. Este SRS especifica completamente los requisitos funcionales y no funcionales del sistema, cubriendo todo su alcance como producto integrado único.

## 1.2 Document Conventions  
Se utilizan las siguientes convenciones:  
- **RFx**: Requisito Funcional del documento fuente  
- **RNFx**: Requisito No Funcional  
- **REQ-xxx**: Requisito detallado en Sección 4  
- Prioridades: **Must-have** (esencial), **Should-have** (deseable)  
- **TBD**: To Be Determined (pendiente de definir)  
- Negritas para entidades clave (**Curso**, **Estudiante**)  
- Cursiva para acciones del usuario (*inscribirse*)  
Las prioridades de requisitos de alto nivel se heredan a los detallados.

## 1.3 Intended Audience and Reading Suggestions  
Este documento está dirigido a:  

| Audiencia             | Rol                                      | Secciones Recomendadas              |
|-----------------------|------------------------------------------|-------------------------------------|
| Desarrolladores       | Implementación técnica                   | 3, 4, 5, Apéndice B                |
| Administradores       | Gestión académica                        | 2.3, 4, 5, 6                       |
| Profesores            | Consulta de horarios y asignaciones      | 2.3, 4.2                           |
| Estudiantes           | Inscripción y consulta                   | 2.3, 4.3-4.4                       |
| Testers/QA            | Validación y pruebas                     | 4, Apéndice C                      |

**Sugerencia de lectura:** Iniciar con Secciones 1-2 (visión general), continuar con Sección 4 por rol de usuario, finalizar con Sección 5 (no funcionales).

## 1.4 Product Scope  
Plataforma UNINET es un sistema web integral para la gestión académica que digitaliza los procesos de inscripción, pago y reporte de una universidad.  

**Funcionalidades principales:**  
- Registro y autenticación por roles  
- Gestión de cursos, horarios y cupos en tiempo real  
- Inscripción automática con validación de requisitos  
- Pagos seguros para cursos de extensión (PayU/MercadoPago/Stripe)  
- Reportes académicos y financieros exportables  
- Notificaciones automáticas y auditoría  

**Beneficios:**  
- Reducción del 80% en procesos manuales  
- Transparencia total en cupos disponibles  
- Incremento en matrícula de cursos de extensión  
- Trazabilidad completa para auditorías académicas  

El sistema alinea con los objetivos institucionales de modernización digital y crecimiento académico.

## 1.5 References  
1. "Historias de Usuario - Plataforma UNINET", Documento interno, 2025  
2. IEEE Std 830-1998, "Recommended Practice for Software Requirements Specifications"  
3. API Documentation: PayU Latam v2.0, MercadoPago v1.0, Stripe API 2025  
4. RFC 5321 - Simple Mail Transfer Protocol (SMTP)  
5. RFC 5322 - Internet Message Format  

Todas las referencias están disponibles en el repositorio del proyecto o sitios oficiales de los proveedores.