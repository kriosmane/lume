ARG PHP_VERSION=8.5
FROM ubuntu:24.04

ARG PHP_VERSION=8.5
ARG WWWGROUP=1000
ARG WWWUSER=1000

ENV DEBIAN_FRONTEND=noninteractive
ENV TZ=UTC
ENV PHP_VERSION=${PHP_VERSION}

RUN ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone

# PHP from ondrej PPA + system tools
RUN apt-get update && apt-get install -y --no-install-recommends gnupg curl ca-certificates zip unzip git \
    && apt-get clean && rm -rf /var/cache/apt/archives/*.deb /var/lib/apt/lists/* \
    && mkdir -p /etc/apt/keyrings \
    && curl -sS 'https://keyserver.ubuntu.com/pks/lookup?op=get&search=0xb8dc7e53946656efbce4c1dd71daeaab4ad4cab6' \
       | gpg --dearmor | tee /etc/apt/keyrings/ppa_ondrej_php.gpg > /dev/null \
    && echo "deb [signed-by=/etc/apt/keyrings/ppa_ondrej_php.gpg] https://ppa.launchpadcontent.net/ondrej/php/ubuntu noble main" \
       > /etc/apt/sources.list.d/ppa_ondrej_php.list \
    && apt-get update && apt-get install -y --no-install-recommends \
        php${PHP_VERSION}-cli \
        php${PHP_VERSION}-fpm \
        php${PHP_VERSION}-mysql \
        php${PHP_VERSION}-mbstring \
        php${PHP_VERSION}-xml \
        php${PHP_VERSION}-zip \
        php${PHP_VERSION}-gd \
        php${PHP_VERSION}-curl \
        php${PHP_VERSION}-bcmath \
        php${PHP_VERSION}-intl \
        php${PHP_VERSION}-soap \
        php${PHP_VERSION}-redis \
        php${PHP_VERSION}-imagick \
        php${PHP_VERSION}-xdebug \
    && apt-get -y autoremove \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# PHP ini (FPM + CLI)
COPY docker/php/php.ini /etc/php/${PHP_VERSION}/fpm/conf.d/99-app.ini
COPY docker/php/php.ini /etc/php/${PHP_VERSION}/cli/conf.d/99-app.ini

# FPM pool (TCP port 9000 per Nginx)
COPY docker/php/www.conf /etc/php/${PHP_VERSION}/fpm/pool.d/www.conf

# Redirige error_log FPM su stderr (standard Docker)
RUN sed -i "s|error_log = .*|error_log = /proc/self/fd/2|" /etc/php/${PHP_VERSION}/fpm/php-fpm.conf

# Node (npm) inside container (opzionale: se preferite node separato, rimuovete)
RUN curl -fsSL https://deb.nodesource.com/setup_20.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && npm install -g npm@latest \
    && npm --version \
    && rm -rf /var/lib/apt/lists/*

# User
RUN groupadd --force -g ${WWWGROUP} php \
    && useradd -ms /bin/bash --no-user-group -g ${WWWGROUP} -u ${WWWUSER} php \
    && mkdir -p /run/php \
    && chown -R php:php /run/php

WORKDIR /var/www/html
EXPOSE 9000
USER php

CMD ["/bin/sh", "-c", "exec /usr/sbin/php-fpm${PHP_VERSION} -F --fpm-config /etc/php/${PHP_VERSION}/fpm/php-fpm.conf"]
