Here’s a concise, ready-to-use README in English.

# Event Management API (Laravel 12, PHP 8.2, MySQL)

A REST API for managing events and attendees with token-based authentication via Laravel Sanctum.

Contents:
- Tech stack and requirements
- Setup and running locally
- Environment configuration
- Database and migrations
- API endpoints and examples
- Queues and scheduler
- Testing (with MySQL)
- Troubleshooting
- Useful Artisan commands
- License

## Tech stack and requirements
- PHP 8.2+
- Composer 2.x
- MySQL 8.x (or compatible)
- Node.js 18+ and npm (for Vite/Tailwind dev build)
- PHP extension: pdo_mysql

Key libraries:
- Laravel 12.x
- Laravel Sanctum
- Vite + Tailwind (optional frontend tooling)

## Setup and running locally
1) Clone and install dependencies:
```shell script
bash
git clone <REPO_URL>
cd <PROJECT_DIR>
composer install
npm install
```


2) Create environment file and app key:
```shell script
bash
cp .env.example .env
php artisan key:generate
```


3) Configure your database (see next section), then run:
```shell script
bash
php artisan migrate
```


4) Start the development server:
```shell script
bash
php artisan serve
# App/API: http://127.0.0.1:8000
```


5) Optional: start the frontend dev server
```shell script
bash
npm run dev
# for production build: npm run build
```


## Environment configuration
Minimal .env example for local MySQL:
```dotenv
dotenv
APP_NAME=Event Management API
APP_ENV=local
APP_KEY=base64:<APP_KEY_PLACEHOLDER>
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

LOG_CHANNEL=stack
LOG_LEVEL=debug

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=event_management
DB_USERNAME=<DB_USERNAME>
DB_PASSWORD=<DB_PASSWORD>

# Queue
QUEUE_CONNECTION=database

# Cache/Session (local)
CACHE_DRIVER=file
SESSION_DRIVER=file

# Sanctum / API
SANCTUM_STATEFUL_DOMAINS=localhost,127.0.0.1
SESSION_DOMAIN=localhost
```


## Database and migrations
1) Create the database:
```sql
sql
CREATE DATABASE IF NOT EXISTS `event_management`
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;
```


2) Ensure pdo_mysql is enabled:
```shell script
bash
php -m | grep -i mysql
```


3) Run schema migrations:
```shell script
bash
php artisan migrate
```


## API endpoints and examples
Authentication uses Laravel Sanctum with personal access tokens.

Endpoints (prefix /api):
- POST /api/login — authenticate and receive an API token
- POST /api/logout — revoke current token (auth required)
- GET /api/user — current user profile (auth required)
- Events:
    - GET /api/events
    - POST /api/events
    - GET /api/events/{event}
    - PUT/PATCH /api/events/{event}
    - DELETE /api/events/{event}
- Attendees (scoped to an event):
    - GET /api/events/{event}/attendees
    - POST /api/events/{event}/attendees
    - GET /api/events/{event}/attendees/{attendee}
    - DELETE /api/events/{event}/attendees/{attendee}

Examples:

- Login:
```shell script
bash
curl -X POST http://127.0.0.1:8000/api/login \
  -H "Content-Type: application/json" \
  -d '{"email":"<EMAIL>","password":"<PASSWORD>"}'
```

Response:
```json
json
{ "token": "<SANCTUM_API_TOKEN>" }
```


- Authenticated request:
```shell script
bash
curl http://127.0.0.1:8000/api/user \
  -H "Authorization: Bearer <SANCTUM_API_TOKEN>"
```


- Create an event:
```shell script
bash
curl -X POST http://127.0.0.1:8000/api/events \
  -H "Authorization: Bearer <SANCTUM_API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Laravel Meetup",
    "description": "Monthly meetup",
    "starts_at": "2025-10-01 18:00:00",
    "ends_at": "2025-10-01 20:00:00",
    "location": "Belgrade"
  }'
```


- Add an attendee to an event:
```shell script
bash
curl -X POST http://127.0.0.1:8000/api/events/1/attendees \
  -H "Authorization: Bearer <SANCTUM_API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{ "name": "John Doe", "email": "john@example.com" }'
```


Note: Field names may vary depending on your actual migrations/models.

## Queues and scheduler
- Queue uses the database driver. Create the jobs table and run a worker:
```shell script
bash
php artisan queue:table
php artisan migrate
php artisan queue:work
```


- Scheduler:
    - Run manually:
```shell script
bash
    php artisan schedule:run
```

- On a server (cron, every minute):
```shell script
bash
    * * * * * php /path/to/artisan schedule:run >> /dev/null 2>&1
```


## Testing (with MySQL)
1) .env.testing:
```dotenv
dotenv
APP_ENV=testing
APP_DEBUG=true

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=event_management_test
DB_USERNAME=<DB_USERNAME>
DB_PASSWORD=<DB_PASSWORD>

CACHE_DRIVER=array
SESSION_DRIVER=array
QUEUE_CONNECTION=sync
```


2) Create the test database:
```shell script
bash
mysql -h 127.0.0.1 -P 3306 -u <DB_USERNAME> -p \
  -e "CREATE DATABASE IF NOT EXISTS \`event_management_test\` CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
```


3) Run fresh migrations and tests:
```shell script
bash
php artisan migrate:fresh --env=testing
php artisan test
```


## Troubleshooting
- Unknown database 'event_management_test':
    - Ensure the DB exists and credentials are correct.
    - Confirm the MySQL port (try 3306/3307/3308 as applicable).
    - Clear config cache before re-running:
```shell script
bash
    php artisan config:clear
```

- Verify pdo_mysql is enabled for the PHP CLI.

## Useful Artisan commands
```shell script
bash
php artisan route:list
php artisan migrate
php artisan migrate:fresh --seed
php artisan queue:table && php artisan migrate
php artisan queue:work
php artisan schedule:run
php artisan tinker
php artisan storage:link
```
