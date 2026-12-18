# Image PHP-FPM de développement — aucun Node.js (AssetMapper).
FROM php:8.5-fpm

ARG UID=1000
ARG GID=1000

RUN apt-get update && apt-get install -y --no-install-recommends \
        git unzip \
        libicu-dev libzip-dev libjpeg-dev libwebp-dev libfreetype-dev \
    && docker-php-ext-configure gd --with-jpeg --with-webp --with-freetype \
    && docker-php-ext-install -j"$(nproc)" intl pdo_mysql gd zip \
    && rm -rf /var/lib/apt/lists/*
# OPcache est compilé d'office en PHP 8.5 : il suffit de l'activer (conf.d/).

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer
COPY docker/php/conf.d/ /usr/local/etc/php/conf.d/

# Utilisateur non-root aligné sur l'utilisateur WSL (évite les fichiers root dans le dépôt)
RUN groupadd --gid "${GID}" app \
    && useradd --uid "${UID}" --gid "${GID}" --create-home --shell /bin/bash app \
    && mkdir -p /var/www/html && chown app:app /var/www/html

ENV COMPOSER_ALLOW_SUPERUSER=0
WORKDIR /var/www/html
USER app
EXPOSE 9000
CMD ["php-fpm"]
