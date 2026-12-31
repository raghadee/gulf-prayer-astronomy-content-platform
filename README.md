# Gulf Prayer Times, Calendar & Astronomy Content Platform

> Portfolio documentation only. The source code is proprietary and is not published. Client names, data and configuration are intentionally omitted.

## 1. Project Overview

A content management system and REST API that powers a calendar application covering prayer times, seasons, Ramadan schedules, holidays and astronomical phenomena across multiple Gulf countries and cities.

## 2. Business Purpose

Give editors one place to manage large, date-based datasets and deliver them quickly to client applications.

## 3. Main Features

- Daily prayer times per city and Gulf capitals
- Perpetual calendar, Ramadan schedule and public holidays
- Agricultural, fishing and palm seasons, star and moon data
- Religious remembrances, photo albums and video gallery
- PDF export of calendar content
- Excel import and export of large datasets
- Push notifications and in-app notification list
- App version and data-update checks for clients

## 4. Technical Architecture

- Laravel application with separate API and dashboard route layers
- Country-scoped management area alongside global management
- Import/export classes per dataset
- Pre-built cached data sets for heavy read endpoints

## 5. Technologies Used

PHP 8.1, Laravel 10, Sanctum, Spatie Translatable, Yajra DataTables, Laravel Excel, DomPDF / mPDF, ar-php, S3-compatible storage (Cloudflare R2), Firebase Cloud Messaging, Bootstrap 5, Sass, Vite, MySQL

## 6. Backend Responsibilities

- REST API for calendar, prayer and astronomy data
- Bulk import pipelines and data caching
- Arabic-aware PDF generation
- Push notification dispatch

## 7. Frontend Responsibilities

- Dashboard interface in Blade and Bootstrap with RTL layout
- Server-side data tables

## 8. Admin Dashboard

- Management of countries, cities, regions and all calendar datasets
- Media libraries (images, sounds, videos)
- Statistics, users and notifications

## 9. API Integration

- REST endpoints consumed by client applications
- Firebase Cloud Messaging for push notifications

## 10. Key Technical Challenges & Solutions

| Challenge | Solution |
|---|---|
| Large date-based datasets per city | Excel import classes, server-side tables and prepared cache data for read endpoints |
| Country-specific content in one system | Country-scoped controllers and data models |
| Arabic text in PDF output | Arabic shaping with ar-php and PDF libraries |

## 11. My Role & Responsibilities

Full-stack developer:

- Backend design and implementation in Laravel
- Database modelling
- Admin dashboard development
- Frontend implementation and integration

## 12. Key Engineering Achievements

- Admin dashboard covering dozens of content types
- Multi-country data delivered through one API
- Bilingual content with RTL support
