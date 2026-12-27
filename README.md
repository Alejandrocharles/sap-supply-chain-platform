# SpiderSystem — Supply Chain Platform

Full-stack university project developed in collaboration with SAP University Alliances, Tecnológico de Monterrey, February–June 2025.

## Overview

SpiderSystem brings inventory, purchasing and alerts into a web application. The project connects a React interface to an Express REST API and SAP HANA persistence.

## Architecture

| Layer | Technology |
| --- | --- |
| Frontend | React, SAP UI5 Web Components |
| Backend | Node.js, Express.js, REST APIs |
| Database | SAP HANA, SQL, stored procedures |
| Authentication | JWT, bcrypt |
| Delivery | GitHub Actions, Vercel, Railway |

## Repository structure

- `Front2/` — frontend application
- `Back/` — backend application
- `Documentos/` — project documentation
- `.github/` — repository automation

## Demo

- [Frontend on Vercel](https://spider-system-deply.vercel.app/)
- [Backend on Railway](https://spidersystemdeply-production.up.railway.app/)
- [Full video demonstration](https://drive.google.com/file/d/1qTf49JE28YN8uP9Fj9s3c_SMuBV-3-w3/view?usp=sharing)

The original demonstration instructions suggest selecting **Crear cuenta** to explore the interface. The backend is normally turned off to save resources, so login, registration and data persistence may not work. The video demonstrates the integrated system.

Local setup requires authorized SAP HANA access and environment configuration. Never commit credentials or real business data.

## My contribution

Contributed to the React frontend and Express/SAP HANA integration within a six-person team. Participated in five sprint reviews with SAP and in the deployment workflow.

## Credits

Team project; this repository is a fork of the [original SpiderSystem deployment](https://github.com/EmilioVidal/SpiderSystemDeply). Credit remains with all original contributors. This is an academic demonstrator, not an official SAP product.
