# Laravel 12 API met Sanctum

Opdracht "API met authenticatie" voor Laravel API's.
Een simpele REST API met token authenticatie (Sanctum) en CRUD voor producten.

## Installeren

```
composer install
cp .env.example .env
php artisan key:generate
```

Maak in MySQL een database `sanctum_api` aan en check de poort en gebruiker in `.env`. Daarna:

```
php artisan migrate
php artisan serve
```

## Routes

| Methode | URL | Login nodig |
|---|---|---|
| POST | /api/register | nee |
| POST | /api/login | nee |
| GET | /api/products | ja |
| POST | /api/products | ja |
| GET | /api/products/{id} | ja |
| PUT | /api/products/{id} | ja |
| DELETE | /api/products/{id} | ja |

## Testen met Postman

In de map staat `Sanctum-API.postman_collection.json`. Die kan je importeren in Postman. Na Login wordt de token automatisch opgeslagen.

Of met de hand:


1. POST `/api/register` met name, email, password en c_password
2. POST `/api/login`, kopieer de token uit het antwoord
3. Zet bij Authorization "Bearer Token" en plak de token
4. Zet bij Headers `Accept: application/json`
5. Test de product routes
