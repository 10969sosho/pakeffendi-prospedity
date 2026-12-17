# Prospedity · Property listings and inquiries

A Laravel site for browsing properties, comparing service packages, and contacting the team. Visitors choose an inquiry subject so the application can record the request and send the corresponding email.

- [Contact form behavior](tests/Feature/ContactUsTest.php) covers the selected subject and email notification.
- [Service packages](tests/Feature/OurServiceTest.php) covers optional descriptions, discounts, and public listings.

## Local data

Configure Laravel with an empty development database, then run `php artisan migrate` from the project root. The [migrations](database/migrations/) define the schema. Use fictional listings and a local mail driver for development.
