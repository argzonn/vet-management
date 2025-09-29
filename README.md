# Vet Clinic Management

A modernized veterinary clinic management backend based on Spring Boot.

## Features
- Owners: manage client records with contact info
- Pets: register pets, types, and relationships to owners
- Visits: schedule and track veterinary visits
- Vets: manage veterinarians and specialties

## Tech Stack
- Spring Boot (Web, Validation, Actuator)
- Thymeleaf (server-side views where applicable)
- Spring Data JPA (Hibernate)
- Flyway (database migrations)
- Spring Security (optional)
- OpenAPI/Swagger (API docs)

## Docker Quickstart (Backend + Frontend + DB)

![Demo](docs/images/demo.gif)

### 1) Start Postgres (Docker Compose)
```bash
cd "$(pwd)"
docker compose up -d
# Exposes Postgres on 5432 with db/user/password: vetclinic
```

### 2) Build backend container image (Java 21)
```bash
cd "spring-petclinic-rest"
./mvnw -Dmaven.test.skip=true spring-boot:build-image \
  -Dspring-boot.build-image.imageName=vetclinic-backend:local
```

### 3) Run backend container
```bash
docker rm -f vetclinic-backend 2>/dev/null || true
docker run -d --name vetclinic-backend \
  --network=petclinic_default \
  -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=postgres,jdbc \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://vetclinic-postgres:5432/vetclinic \
  -e SPRING_DATASOURCE_USERNAME=vetclinic \
  -e SPRING_DATASOURCE_PASSWORD=vetclinic \
  -e SPRING_FLYWAY_ENABLED=false \
  -e PETCLINIC_SECURITY_JWT_SECRET="dev-secret-change-me" \
  -e PETCLINIC_SECURITY_JWT_EXPIRATION=3600000 \
  -e SPRINGDOC_API_DOCS_ENABLED=false \
  -e SPRINGDOC_SWAGGER_UI_ENABLED=false \
  vetclinic-backend:local
```

Health check:
```bash
curl http://localhost:8080/actuator/health
```

### 4) Build frontend container image (Angular on NGINX)
Use Node 20 and install with legacy peer deps inside Docker to avoid ERESOLVE.
```bash
cd "../spring-petclinic-angular"
docker build -t vetclinic-frontend:local -f - . <<'EOF'
ARG NODE_VERSION=20-alpine
ARG NGINX_VERSION=1.25-alpine

FROM node:${NODE_VERSION} AS build
WORKDIR /workspace
COPY . .
RUN printf "registry=https://registry.npmjs.org\nlegacy-peer-deps=true\n" > .npmrc \
 && npm ci \
 && npm run build

FROM nginx:${NGINX_VERSION} AS runtime
COPY --from=build /workspace/dist/ /usr/share/nginx/html/
# Ensure NGINX listens on 8080 inside the container
RUN sed -i 's/listen\s\+80;/listen 8080;/' /etc/nginx/conf.d/default.conf \
 && sed -i 's/listen  \[::\]:80;/listen  [::]:8080;/' /etc/nginx/conf.d/default.conf
EXPOSE 8080
EOF
```

Run frontend:
```bash
docker rm -f vetclinic-frontend 2>/dev/null || true
docker run -d --name vetclinic-frontend -p 4200:8080 vetclinic-frontend:local
```

Open the app:
- Frontend: http://localhost:4200
- Backend health: http://localhost:8080/actuator/health

### Troubleshooting
- If backend fails with Flyway/Postgres version errors: keep `SPRING_FLYWAY_ENABLED=false` for local dev.
- If backend logs show missing beans for AuthenticationManager: rebuild after pulling latest (we provide the bean in `SecurityConfig`).
- If frontend shows connection reset on 4200: ensure container listens on 8080 and the port mapping is `-p 4200:8080`.
- Inspect logs:
```bash
docker logs --tail=200 vetclinic-backend
docker logs --tail=200 vetclinic-frontend
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

## Credits
Based on Spring Petclinic (Apache-2.0). Changes by Argzon Bajqinca.

## License
All new work © Argzon Bajqinca. See:
- `LICENSE` (MIT for additions)
- `LICENSE-ADDITIONS.md` (list of new files/edits)

## Performance Notes (N+1 reductions)
- Owners list: added JPA `@EntityGraph` with pets and a paginated endpoint (`GET /api/owners/page?page=0&size=20&sort=lastName,asc`).
  - Before: listing owners could trigger N+1 queries (1 for owners + 1 per owner's pets).
  - After: constant query count (owners + pets fetched together) and pagination for stable performance.
- Vets list: added `@EntityGraph` to fetch specialties eagerly in one query.
  - Before: 1 + N queries to fetch specialties.
  - After: single constant query.
