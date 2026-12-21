<p align="center">
  <img src="assets/header.png" alt="Modo Playa" width="100%" />
</p>

# Modo Playa · Visión general

<p align="center">
  <a href="README.md">English</a> ·
  <a href="https://modo-playa-app.web.app/"><strong>Abrir el catálogo</strong></a> ·
  <a href="https://modo-playa-admin.web.app/">Panel administrativo</a> ·
  <a href="https://api-playa.matiasgaleano.dev/docs">Referencia de la API</a>
</p>

Modo Playa es un catálogo de alojamientos turísticos en Villa Gesell, Mar de las Pampas y Mar Azul. Los visitantes buscan alojamiento y consultan cada destino sin registrarse. Los propietarios publican y gestionan sus alojamientos desde un panel propio. Una API multi-tenant concentra las reglas de negocio, los permisos y el procesamiento de imágenes.

Este repositorio documenta el sistema completo. El código vive en el repositorio de cada componente.

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/catalog.jpg" alt="Catálogo de alojamientos" /></td>
    <td width="50%" valign="top"><img src="assets/destinations.jpg" alt="Destino con clima, sol y puntos de interés" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Catálogo con búsqueda y filtros</sub></td>
    <td align="center"><sub>Destino con clima, sol y puntos de interés</sub></td>
  </tr>
</table>

## Qué ofrece

**Catálogo público**

- Alojamientos paginados con búsqueda y filtros por ciudad, tipo, precio, ambientes, huéspedes, distancia a la playa, comodidades y fechas disponibles.
- Detalle de cada alojamiento con imágenes y datos de contacto.
- Favoritos guardados en el dispositivo.
- Destinos con clima actual, pronóstico, amanecer, atardecer y puntos de interés que abren en Google Maps.
- Tema claro, oscuro o del sistema, en la web y en Android mediante Capacitor.

**Panel administrativo**

- Alta y edición de alojamientos con hasta cinco imágenes, imagen principal, visibilidad pública y fechas ocupadas.
- Contactos, usuarios y resumen general de cada propietario.
- Perfil con foto, cambio de contraseña, activación de cuenta y recuperación por correo.

## Repositorios

| Repositorio | Responsabilidad | Stack |
| --- | --- | --- |
| [`modo-playa-app`](https://github.com/matigaleanodev/modo-playa-app) | Catálogo público, anónimo y mobile-first | Angular, Ionic, Capacitor |
| [`modo-playa-admin`](https://github.com/matigaleanodev/modo-playa-admin) | Gestión autenticada por propietario | Angular, Ionic |
| [`modo-playa-api-cloud`](https://github.com/matigaleanodev/modo-playa-api-cloud) | API en producción: catálogo, identidad, gestión e imágenes | TypeScript, AWS Lambda, AWS CDK |
| [`modo-playa-api`](https://github.com/matigaleanodev/modo-playa-api) | Implementación NestJS del mismo contrato, conservada para recuperación | NestJS, Docker |

## Arquitectura

[![Diagrama de arquitectura de Modo Playa](diagrams/rendered/modo-playa-ecosystem.png)](https://matiasgaleano.dev/architecture/modo-playa/es)

Los dos clientes consumen el mismo contrato en `api-playa.matiasgaleano.dev`. CloudFront elige el origen según la ruta: las rutas JSON van a API Gateway y a funciones Lambda separadas por dominio, y la gestión de alojamientos e imágenes va a una Lambda Web Function con HTTP nativo que recibe cargas multipart. MongoDB guarda los datos y Cloudflare R2 las imágenes procesadas.

[Arquitectura en detalle](docs/architecture.es.md) · [Fuentes del diagrama](diagrams/README.es.md)

## Stack e infraestructura

- **Clientes:** Angular standalone con signals, Ionic y Capacitor, publicados en Firebase Hosting.
- **API:** Node.js 24, TypeScript estricto, Middy, AJV y Mongoose sobre AWS Lambda.
- **AWS:** CloudFront, API Gateway HTTP API, Lambda, Lambda Web Functions y SSM Parameter Store, definidos con AWS CDK.
- **Datos y servicios:** MongoDB, Cloudflare R2, Resend, Open-Meteo y Sunrise-Sunset.
- **Entrega:** GitHub Actions con OIDC hacia AWS.

---

<sub>Diseñado y desarrollado por <a href="https://matiasgaleano.dev">Matías Galeano</a>.</sub>
