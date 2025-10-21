# Laravel Docker Setup

This project contains Docker configuration for a Laravel application with PostgreSQL 17.

## Services

- **app**: Laravel PHP 8.2 application with FPM
- **nginx**: Nginx web server (accessible on port 8080)
- **db**: PostgreSQL 17 database

## Quick Start

1. **Clone or create your Laravel project** in this directory
2. **Copy environment file**:
   ```bash
   cp .env.example .env
   ```
3. **Update your .env file** with the following database configuration:
   ```
   DB_CONNECTION=pgsql
   DB_HOST=db
   DB_PORT=5432
   DB_DATABASE=laravel_db
   DB_USERNAME=laravel_user
   DB_PASSWORD=laravel_password
   SESSION_DRIVER=database
   ```

4. **Build and start the containers**:
   ```bash
   docker-compose up -d --build
   ```

5. **Install dependencies and generate app key**:
   ```bash
   docker-compose exec app composer install
   docker-compose exec app php artisan key:generate
   ```

6. **Run migrations**:
   ```bash
   docker-compose exec app php artisan migrate
   ```

7. **Access your application** at http://localhost:8080

## Useful Commands

- **View logs**: `docker-compose logs -f`
- **Execute commands in app container**: `docker-compose exec app php artisan [command]`
- **Access database**: `docker-compose exec db psql -U laravel_user -d laravel_db`
- **Stop containers**: `docker-compose down`
- **Rebuild containers**: `docker-compose up -d --build`

## Database Configuration

The PostgreSQL database is configured with:
- Database: `laravel_db`
- Username: `laravel_user`
- Password: `laravel_password`
- Port: `5432` (exposed to host)

## Session Storage

Sessions are configured to use the database by default (as requested). The `sessions` table will be created when you run migrations.

## File Structure

```
.
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── docker/
│   └── nginx/
│       └── default.conf
└── README.md
```
