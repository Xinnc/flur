FROM php:8.3-fpm-alpine

# Установка рабочих директорий
WORKDIR /app

# Установка системных зависимостей
RUN apk add --no-cache \
    postgresql-dev \
    curl \
    unzip \
    imagemagick-dev \
    autoconf \
    g++ \
    make \
    libtool \
    pkgconfig

# Установка PHP расширений
RUN docker-php-ext-install pdo pdo_pgsql bcmath
RUN pecl install imagick && docker-php-ext-enable imagick

# Установка Composer
RUN curl -sS https://getcomposer.org/installer | php -- \
    --install-dir=/usr/local/bin --filename=composer

# Копируем весь исходный код приложения
COPY ./backend /app

# Установка зависимостей через Composer
RUN composer install --no-dev --optimize-autoloader --no-interaction

# Оптимизация автозагрузки
RUN composer dump-autoload --optimize

# Настройка php.ini
RUN mv "$PHP_INI_DIR/php.ini-production" "$PHP_INI_DIR/php.ini"

# Очистка сборочных пакетов
RUN apk del autoconf g++ make libtool pkgconfig && rm -rf /var/cache/apk/*

# Laravel-specific: убедитесь, что storage и bootstrap/cache доступны
RUN chmod -R 775 storage bootstrap/cache || true

# Открываем порт
EXPOSE 8000