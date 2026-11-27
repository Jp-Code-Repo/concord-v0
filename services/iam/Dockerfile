
# IAM service image.
#
# Dependencies and application code are installed INTO the image.
# Production runs from this image without mounting application source code
# from the host.
#
# Build the shared base first: docker compose build php-base
FROM concord/php:8.3

ENV COMPOSER_ALLOW_SUPERUSER=1

WORKDIR /var/www

# 1) Dependency layer: rebuilt only when composer.json / composer.lock change.
COPY composer.json composer.lock ./
RUN composer install --no-dev --no-scripts --no-autoloader --prefer-dist --no-interaction

# 2) Application code (.dockerignore keeps host vendor/, .env and caches out).
COPY . .

# 3) Generate optimized production autoloader and Laravel package manifest.
RUN composer dump-autoload --no-dev --optimize --no-scripts \
 && php artisan package:discover --ansi \
 && mkdir -p storage/framework/cache/data storage/framework/views storage/framework/sessions \
             storage/logs bootstrap/cache \
 && chown -R www-data:www-data storage bootstrap/cache
