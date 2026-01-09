# Govconnect

Project ini adalah implementasi Microservices yang tertdiri dari beberapa service terpisah, API Gateway, dan Frontend.

## Daftar Repository untuk Setiap Services-nya

### 1. Frontend
- Next.Js dan TypeScript
  Link Repository : https://github.com/Fadilyas-Fathuris/frontend.git

### 2. Govconnect-Gateway (API Gateway)
- Laravel
  Link Repository : https://github.com/Fadilyas-Fathuris/govconnect-gateway.git

### 3. Microservices

- Auth-Service
  Link Repository : https://github.com/Fadilyas-Fathuris/auth-service.git

- Population-Service
  Link Repository : https://github.com/Fadilyas-Fathuris/population-service.git

- Village-Service
  Link Repository : https://github.com/Fadilyas-Fathuris/village-service.git

- Dashboard-Aggregator
  Link Repository : https://github.com/Fadilyas-Fathuris/dashboard-aggregator.git

## Arsitektur Sistem
Frontend -> API Gateway -> Microservices, Menggunakan komunikasi REST API. Implementasi GraphQL juga diterapkan pada Gateway dengan menyasar service Dashboard-Aggregator.

## Catatan
Setiap service memiliki repository terpisah sesuai prinsip microservices.
