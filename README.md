# CUJ Telugu Community Platform

A full-stack community platform for Telugu students, alumni and faculty at the Central University of Jharkhand (CUJ). Members can create profiles, find each other in a community directory, browse events and view a gallery, with access controlled by role and administrator verification.

**Live demo:** https://cuj-telugu-community.vercel.app
**Backend API:** https://msaditya1510-cujtelugucommunity.hf.space
*(The backend runs on a free tier, so the first request after inactivity can be slow.)*

<p align="center">
  <img src="docs/images/home.png" width="48%" alt="CUJ Telugu Community home page">
  <img src="docs/images/directory.png" width="48%" alt="Directory Page">
    <img src="docs/images/profile.png" width="48%" alt="Profile Page">
</p>
<!-- TODO: add: "Used by XX registered members." -->

## Features

- **Community directory** with search across students, professors and alumni
- **Profiles:** create and manage your own profile, with profile image upload
- **Events:** upcoming and past event listings
- **Gallery** of community photos
- **Contact cards:** search and profile lookup
- **Session-based authentication** and **role-based authorization**
- **Administrator verification** of members
- **Separate API boundaries** for public, authenticated user and administrative access
- Responsive UI for desktop and mobile



## Architecture

```mermaid
flowchart LR
  Browser --> Frontend[React + TypeScript frontend<br/>Vercel]
  Frontend -->|REST APIs| API[Spring Boot backend<br/>Hugging Face Spaces]
  API --> DB[(PostgreSQL)]
  API --> Cloud[Cloudinary<br/>profile images]
```

The backend follows a layered design:

- **Controller:** handles HTTP requests and responses
- **Service:** contains the business logic
- **Repository:** talks to the database through Spring Data JPA / Hibernate
- **DTOs and entities:** keep API payloads separate from database models

### Access model

| Boundary | Who can use it |
| --- | --- |
| Public | Anyone (for example, public stats) |
| User | Authenticated, verified members |
| Admin | Administrators only |

Authenticated endpoints resolve the current user from the session, so a member can only read and update their own profile.

### Image handling

Profile images are stored in Cloudinary. Replacing a profile image is designed to be failure-safe, so a failed upload does not leave a member without a working image.


## Tech stack

**Frontend:** React, TypeScript, Vite, Tailwind CSS
**Backend:** Java, Spring Boot, REST APIs, Spring Data JPA / Hibernate
**Database:** PostgreSQL
**Storage:** Cloudinary
**Deployment:** Vercel (frontend), Hugging Face Spaces (backend)

## Sample API endpoints

**User profile**
- `GET /api/users/me`
- `PUT /api/users/me`

**Events**
- `GET /api/events`
- `GET /api/events/{id}`
- `GET /api/events/upcoming`
- `GET /api/events/past`

**Contact cards**
- `GET /api/contact-cards/search`
- `GET /api/contact-cards/profile/{id}`

**Public**
- `GET /api/public/stats`

<!-- TODO: add the admin route prefix and a line about what admins can do -->

## Project structure

```text
frontend/
  src/
    components/
    pages/
    contexts/

backend/
  src/main/java/
    controller/
    service/
    repository/
    entity/
    dto/
```

## Run locally

Clone the repository:

```bash
git clone https://github.com/m-s-shanmukha-aditya/cuj-telugu-community.git
cd cuj-telugu-community
```

**Frontend**

```bash
cd frontend
npm install
npm run dev
```

**Backend**

```bash
cd backend
./mvnw spring-boot:run
```

### Environment variables

Frontend (`.env`):

```properties
VITE_API_URL=http://localhost:8080
```

Backend (`application.properties` or environment):

```properties
spring.datasource.url=YOUR_DATABASE_URL
spring.datasource.username=USERNAME
spring.datasource.password=PASSWORD
```

Cloudinary credentials are also required for image uploads.

<!-- TODO: add the exact Cloudinary variable names used -->

## Testing

- JUnit tests for API endpoints and core business logic are in progress.

## Deployment

- Frontend on Vercel.
- Backend on Hugging Face Spaces, with environment variables configured for the database and API endpoints.
- A scheduled GitHub Actions workflow pings the backend periodically to reduce cold-start latency.

## Roadmap

- [ ] Expand test coverage and run tests in CI with GitHub Actions
- [ ] Add an architecture diagram and screenshots to the repository
- [ ] Containerise the backend with Docker and a `docker-compose` setup for local development
- [ ] Pagination and filters for the member directory

## Author

Built by [Shanmukha Aditya](https://github.com/m-s-shanmukha-aditya) · [Portfolio](https://shanmukha-aditya.vercel.app) · [LinkedIn](https://linkedin.com/in/m-s-shanmukha-aditya)