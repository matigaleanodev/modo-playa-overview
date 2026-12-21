# Arquitectura

[English](architecture.md) · [Volver al README](../README.es.md)

[![Diagrama de arquitectura de Modo Playa](../diagrams/rendered/modo-playa-ecosystem.png)](https://matiasgaleano.dev/architecture/modo-playa/es)

## Componentes

| Componente | Repositorio | Responsabilidad |
| --- | --- | --- |
| Catálogo público | [`modo-playa-app`](https://github.com/matigaleanodev/modo-playa-app) | Búsqueda, detalle, favoritos locales y destinos. Solo consume rutas públicas. |
| Panel administrativo | [`modo-playa-admin`](https://github.com/matigaleanodev/modo-playa-admin) | Sesión, alojamientos, imágenes, disponibilidad, contactos, usuarios y perfil. |
| API | [`modo-playa-api-cloud`](https://github.com/matigaleanodev/modo-playa-api-cloud) | Contrato HTTP, reglas de negocio, permisos, imágenes e infraestructura como código. |
| Implementación de recuperación | [`modo-playa-api`](https://github.com/matigaleanodev/modo-playa-api) | NestJS con el mismo contrato de clientes, fuera del camino de las solicitudes en producción. |

Los clientes se publican en Firebase Hosting y la API en AWS. Cada componente se entrega por separado.

## Entrada y enrutamiento

Toda la API se expone en `https://api-playa.matiasgaleano.dev` detrás de CloudFront, sin caché, conservando el header `Authorization`. CloudFront elige el origen según la ruta:

| Grupo | Rutas | Origen |
| --- | --- | --- |
| `health` | `/api/health`, `/docs`, `/openapi.json` | API Gateway HTTP API + Lambda |
| `identity` | `/api/auth/*`, `/api/admin/users` | API Gateway HTTP API + Lambda |
| `catalog` | `/api/lodgings`, `/api/destinations` | API Gateway HTTP API + Lambda |
| `management` | `/api/admin/contacts`, `/api/admin/dashboard` | API Gateway HTTP API + Lambda |
| `media` | `/api/admin/lodgings/*`, `/api/admin/lodging-image-uploads`, `/api/auth/me/profile-image` | Lambda Web Function |

Cada grupo se empaqueta y despliega como una función independiente. Las cuatro funciones de eventos solo aceptan solicitudes que llegan desde CloudFront con un header de verificación; la Web Function solo acepta solicitudes firmadas por CloudFront mediante IAM y OAC. El contrato completo está publicado en [OpenAPI](https://api-playa.matiasgaleano.dev/openapi.json) y en [Swagger UI](https://api-playa.matiasgaleano.dev/docs).

## Propietarios y permisos

El catálogo es anónimo y solo devuelve alojamientos visibles, sin datos del propietario ni claves internas de almacenamiento. El panel envía un JWT con el rol y el `ownerId` del usuario. Cada operación administrativa se limita a los recursos de ese propietario. Un `SUPERADMIN` puede crear recursos para otro propietario enviando `targetOwnerId` de forma explícita.

## Imágenes

La gestión de alojamientos y la carga de imágenes comparten la Lambda Web Function. Su runtime HTTP nativo recibe `multipart/form-data` sin pasar por API Gateway, lo que permite imágenes de hasta 10 MiB por alojamiento y 5 MiB por perfil.

La API valida tipo y tamaño, normaliza cada imagen con Sharp y la guarda en Cloudflare R2. Durante el alta de un alojamiento, el panel sube borradores asociados a un `uploadSessionId` y los confirma al crear el alojamiento con `pendingImageIds`. El backend se encarga de la imagen principal, el límite de cinco imágenes por alojamiento, la expiración de borradores y la limpieza de objetos. Los clientes nunca escriben directamente en el bucket.

## Datos y servicios externos

- **MongoDB:** alojamientos, disponibilidad, contactos, usuarios y borradores de imágenes.
- **Cloudflare R2:** imágenes procesadas de alojamientos y perfiles.
- **Resend:** correos de activación de cuenta y recuperación de contraseña.
- **Open-Meteo y Sunrise-Sunset:** clima, pronóstico y horarios de sol de cada destino.

## Configuración y entrega

La infraestructura se define con AWS CDK. Los valores sensibles se cargan desde secrets de GitHub en SSM Parameter Store como `SecureString`, y cada función solo puede leer los parámetros que necesita. GitHub Actions valida cada cambio y despliega con OIDC, sin credenciales permanentes. El detalle operativo está en la [guía de entrega de la API](https://github.com/matigaleanodev/modo-playa-api-cloud/blob/dev/DEPLOYMENT.es.md).

## Recuperación

La implementación NestJS conserva el mismo contrato de clientes y los mismos datos en MongoDB y R2. Si la API en AWS tuviera una falla persistente, el dominio de la API puede volver a dirigirse a esa implementación sin cambios en los clientes.
