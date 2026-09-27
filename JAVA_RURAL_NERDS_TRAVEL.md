# Rural Nerds Travel

A travel application for destinations and bookable products, built as a testing ground for Spring Boot, modular boundaries, and the rest of a production-shaped Java stack.

## Project Overview

Rural Nerds Travel is a server-rendered travel app. Visitors browse destinations and products (flights, stays, car hire, and activities). Signed-in agents and admins manage the catalog from a dashboard. The point of the project is to practice the pieces a real travel system needs: a location model, product types, search, sign-in, and observability, on current Spring.

## Key Features

- 🗺️ **Destination catalog** — Countries, cities, airports, addresses, and coordinates in one location hierarchy
- ✈️ **Travel products** — Flights, accommodation, car hire, activities, and a catch-all type, each tied to a destination
- 🔎 **HTMX search** — Location and product search that swaps results in place and keeps a shareable query URL
- 🌤️ **Destination detail** — Weather, country facts, and exchange rates on the public destination page
- 🔐 **Sign-in** — Form login plus OAuth2 (Google, GitHub, Facebook, and Microsoft), with user, agent, and admin roles
- 📊 **Agent dashboard** — Catalog counts, recent locations and products, and geocoding status for agent and admin users
- 📍 **Geocoding** — LocationIQ by default, Mapbox as an option, with health and metrics around the client
- 📈 **Observability** — Micrometer metrics, OpenTelemetry tracing, and a Grafana LGTM stack for local runs

## Architecture

The app follows Spring Modulith. Each feature under `com.dillius.travel` is a module (`account`, `location`, `product`, `search`, `home`, `dashboard`, `weather`, `currency`, `country`, `admin`) with its public types in the module root and persistence behind `internal`. Module boundaries are verified in the test suite.

The web tier is Thymeleaf. HTMX covers search and a few dashboard actions. Schema changes go through Flyway. Hibernate validates the schema and does not create or alter tables. Production images are GraalVM native binaries. The JVM path is for local development and pull-request checks.

## Repository Access

**Private Repository**: https://github.com/dillius/travel

## Request Access

This is a private repository. To request access to the source:

1. **Visit my homepage**: https://dillius.com
2. **Navigate to the Contact section** on the homepage
3. **Submit a request** using the Contact Me form with:
   - Your name and email
   - Reason for access (code review, collaboration, learning, etc.)
   - Brief background about your Java or Spring experience
   - Specific areas of the codebase you're interested in

## What You'll Find

The complete codebase includes:

- **Location model** — A single location table with a type enum, parent links, ISO country codes, and IATA airport codes
- **Product model** — A sealed product hierarchy for flights, stays, cars, activities, and other products
- **Security configuration** — Form login, OAuth2 client login, and role checks on the dashboard and admin screens
- **Search** — HTMX fragment responses for live results and a full search page for the same query
- **External data** — Weather, country information, exchange rates, and pluggable geocoding
- **Native image build** — A GraalVM Dockerfile, reachability hints, and a native profile for production
- **Tests** — JUnit 5 with Testcontainers (PostgreSQL and Grafana LGTM), MVC slices, and Modulith verification

## Tech Stack

- **Language**: Java 25
- **Framework**: Spring Boot 4, Spring Modulith
- **Web**: Thymeleaf, HTMX, Bootstrap 5
- **Data**: PostgreSQL, Flyway, Spring Data JPA (Hibernate)
- **Security**: Spring Security with form login and OAuth2
- **Build**: Gradle (Kotlin DSL), Spotless with Palantir Java Format
- **Observability**: Micrometer, Prometheus, OpenTelemetry, Grafana LGTM
- **Runtime**: GraalVM native image for production, JVM for local development
- **Testing**: JUnit 5, Testcontainers, Spring Modulith test support

## Development Highlights

- **Modules are enforced**: Importing another module's `internal` package fails the test suite
- **Migrations own the schema**: Flyway applies changes; JPA is set to validate
- **Two run modes**: Testcontainers or Docker Compose for Postgres and the LGTM stack during development
- **Native is the deploy path**: Production runs the native image; the JVM image is for local work and PR checks
- **Formatting is CI**: Palantir Java Format via Spotless, so unformatted code does not merge

---

*This project is a testing ground for travel-domain modeling and current Spring practice. Access is granted for educational, collaborative, and professional purposes.*
