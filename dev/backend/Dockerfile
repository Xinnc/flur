FROM php:8.3-cli-alpine

WORKDIR /app

# Минимальный набор зависимостей
RUN apk add --no-cache \
    postgresql-dev \
    curl \
    unzip

# Установка PHP расширений
RUN docker-php-ext-install pdo pdo_pgsql

# Установка Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Сначала копируем ВЕСЬ код
COPY . /app

# Затем устанавливаем зависимости (теперь artisan доступен)
RUN composer install --no-dev --optimize-autoloader --no-interaction

# Права на запись
RUN chmod -R 775 storage bootstrap/cache

EXPOSE 8000

CMD ["php", "artisan", "serve", "--host=0.0.0.0", "--port=8000"]
