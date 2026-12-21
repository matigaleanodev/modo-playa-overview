<p align="center">
  <img src="assets/header.png" alt="Modo Playa" width="100%" />
</p>

# Modo Playa Overview

<p align="center">
  <a href="README.es.md">Español</a> ·
  <a href="https://modo-playa-app.web.app/"><strong>Open the catalog</strong></a> ·
  <a href="https://modo-playa-admin.web.app/">Admin panel</a> ·
  <a href="https://api-playa.matiasgaleano.dev/docs">API reference</a>
</p>

Modo Playa is a vacation rental catalog for Villa Gesell, Mar de las Pampas and Mar Azul, on the Argentine coast. Visitors browse lodgings and explore each destination without an account. Owners publish and manage their lodgings from their own panel. A multi-tenant API owns the business rules, access control and image processing.

This repository documents the whole system. The code lives in each component's repository.

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/catalog.jpg" alt="Lodging catalog" /></td>
    <td width="50%" valign="top"><img src="assets/destinations.jpg" alt="Destination with weather, sun times and points of interest" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Catalog with search and filters</sub></td>
    <td align="center"><sub>Destination with weather, sun times and points of interest</sub></td>
  </tr>
</table>

## What it does

**Public catalog**

- Paginated lodgings with search and filters by city, type, price, rooms, guests, distance to the beach, amenities and available dates.
- Lodging detail with images and contact details.
- Favorites saved on the device.
- Destinations with current weather, forecast, sunrise, sunset and points of interest that open in Google Maps.
- Light, dark or system theme, on the web and on Android through Capacitor.

**Admin panel**

- Create and edit lodgings with up to five images, a main image, public visibility and booked dates.
- Contacts, users and an overview for each owner.
- Profile with photo, password change, account activation and email recovery.

## Repositories

| Repository | Responsibility | Stack |
| --- | --- | --- |
| [`modo-playa-app`](https://github.com/matigaleanodev/modo-playa-app) | Anonymous, mobile-first public catalog | Angular, Ionic, Capacitor |
| [`modo-playa-admin`](https://github.com/matigaleanodev/modo-playa-admin) | Authenticated management per owner | Angular, Ionic |
| [`modo-playa-api-cloud`](https://github.com/matigaleanodev/modo-playa-api-cloud) | Production API: catalog, identity, management and images | TypeScript, AWS Lambda, AWS CDK |
| [`modo-playa-api`](https://github.com/matigaleanodev/modo-playa-api) | NestJS implementation of the same contract, kept for recovery | NestJS, Docker |

## Architecture

[![Modo Playa architecture diagram](diagrams/rendered/modo-playa-ecosystem.en.png)](https://matiasgaleano.dev/architecture/modo-playa/en)

Both clients use the same contract at `api-playa.matiasgaleano.dev`. CloudFront picks an origin by path: JSON routes go to API Gateway and Lambda functions split by domain, while lodging management and images go to a Lambda Web Function with native HTTP that accepts multipart uploads. MongoDB stores the data and Cloudflare R2 stores the processed images.

[Architecture in detail](docs/architecture.md) · [Diagram sources](diagrams/README.md)

## Stack and infrastructure

- **Clients:** standalone Angular with signals, Ionic and Capacitor, served from Firebase Hosting.
- **API:** Node.js 24, strict TypeScript, Middy, AJV and Mongoose on AWS Lambda.
- **AWS:** CloudFront, API Gateway HTTP API, Lambda, Lambda Web Functions and SSM Parameter Store, defined with AWS CDK.
- **Data and services:** MongoDB, Cloudflare R2, Resend, Open-Meteo and Sunrise-Sunset.
- **Delivery:** GitHub Actions with OIDC to AWS.

---

<sub>Designed and built by <a href="https://matiasgaleano.dev">Matías Galeano</a>.</sub>
