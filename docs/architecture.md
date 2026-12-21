# Architecture

[Español](architecture.es.md) · [Back to README](../README.md)

[![Modo Playa architecture diagram](../diagrams/rendered/modo-playa-ecosystem.en.png)](https://matiasgaleano.dev/architecture/modo-playa/en)

## Components

| Component | Repository | Responsibility |
| --- | --- | --- |
| Public catalog | [`modo-playa-app`](https://github.com/matigaleanodev/modo-playa-app) | Search, detail, local favorites and destinations. Uses public routes only. |
| Admin panel | [`modo-playa-admin`](https://github.com/matigaleanodev/modo-playa-admin) | Session, lodgings, images, availability, contacts, users and profile. |
| API | [`modo-playa-api-cloud`](https://github.com/matigaleanodev/modo-playa-api-cloud) | HTTP contract, business rules, access control, images and infrastructure as code. |
| Recovery implementation | [`modo-playa-api`](https://github.com/matigaleanodev/modo-playa-api) | NestJS with the same client contract, outside the production request path. |

The clients are served from Firebase Hosting and the API runs on AWS. Each component ships independently.

## Ingress and routing

The whole API is exposed at `https://api-playa.matiasgaleano.dev` behind CloudFront, uncached, with the `Authorization` header preserved. CloudFront picks the origin by path:

| Group | Routes | Origin |
| --- | --- | --- |
| `health` | `/api/health`, `/docs`, `/openapi.json` | API Gateway HTTP API + Lambda |
| `identity` | `/api/auth/*`, `/api/admin/users` | API Gateway HTTP API + Lambda |
| `catalog` | `/api/lodgings`, `/api/destinations` | API Gateway HTTP API + Lambda |
| `management` | `/api/admin/contacts`, `/api/admin/dashboard` | API Gateway HTTP API + Lambda |
| `media` | `/api/admin/lodgings/*`, `/api/admin/lodging-image-uploads`, `/api/auth/me/profile-image` | Lambda Web Function |

Each group is packaged and deployed as its own function. The four event functions only accept requests that arrive from CloudFront with a verification header; the Web Function only accepts requests signed by CloudFront through IAM and OAC. The full contract is published as [OpenAPI](https://api-playa.matiasgaleano.dev/openapi.json) and in [Swagger UI](https://api-playa.matiasgaleano.dev/docs).

## Owners and access control

The catalog is anonymous and only returns visible lodgings, without owner data or internal storage keys. The admin panel sends a JWT carrying the user's role and `ownerId`. Every admin operation is limited to that owner's resources. A `SUPERADMIN` can create resources for another owner by sending `targetOwnerId` explicitly.

## Images

Lodging management and image uploads share the Lambda Web Function. Its native HTTP runtime receives `multipart/form-data` without going through API Gateway, which allows images of up to 10 MiB per lodging and 5 MiB per profile.

The API checks type and size, normalizes each image with Sharp and stores it in Cloudflare R2. While a lodging is being created, the admin panel uploads drafts tied to an `uploadSessionId` and confirms them on creation with `pendingImageIds`. The backend handles the main image, the five-image limit per lodging, draft expiration and object cleanup. Clients never write to the bucket directly.

## Data and external services

- **MongoDB:** lodgings, availability, contacts, users and image drafts.
- **Cloudflare R2:** processed lodging and profile images.
- **Resend:** account activation and password recovery emails.
- **Open-Meteo and Sunrise-Sunset:** weather, forecast and sun times for each destination.

## Configuration and delivery

The infrastructure is defined with AWS CDK. Sensitive values are loaded from GitHub secrets into SSM Parameter Store as `SecureString`, and each function can only read the parameters it needs. GitHub Actions validates every change and deploys through OIDC, without long-lived credentials. Operational details are in the [API delivery guide](https://github.com/matigaleanodev/modo-playa-api-cloud/blob/dev/DEPLOYMENT.md).

## Recovery

The NestJS implementation keeps the same client contract and the same data in MongoDB and R2. If the AWS API had a persistent failure, the API domain can point back to that implementation without client changes.
