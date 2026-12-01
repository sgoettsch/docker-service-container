FROM ghcr.io/php/pie:bin@sha256:2ca18ec63249ff2d8b9936afeea88ab2e9225041980c16b7ad99ce0fccb014a6 AS pie-installer

### ------------------------------------------------
### Builder stage – OpenSwoole
### ------------------------------------------------
FROM ghcr.io/phpstan/phpstan:latest-php8.6@sha256:6675eb62dfb8705ef09be06cadd1c62921ee69ad72f3a2eb8bcf8e06cf1ad0d1 AS openswoole-builder

# Openswoole
# renovate: datasource=github-tags depName=openswoole/swoole-src versioning=semver
ENV OPENSWOOLE_VERSION="v26.11.1"
RUN apk add --no-cache linux-headers && \
    apk add --no-cache libstdc++ postgresql-dev libpq liburing liburing-dev && \
    apk add --no-cache --virtual .build-deps $PHPIZE_DEPS curl-dev openssl-dev pcre-dev pcre2-dev zlib-dev && \
    docker-php-ext-install sockets && \
    docker-php-source extract && \
    cd /tmp && git clone https://github.com/openswoole/ext-openswoole.git
WORKDIR /tmp/ext-openswoole
RUN git checkout ${OPENSWOOLE_VERSION} && \
    phpize && \
    ./configure --enable-openssl --enable-hook-curl --enable-http2 --enable-mysqlnd && \
    make && \
    make install && \
    strip /usr/local/lib/php/extensions/*/openswoole.so

### ------------------------------------------------
### Final image
### ------------------------------------------------
FROM ghcr.io/phpstan/phpstan:latest-php8.6@sha256:6675eb62dfb8705ef09be06cadd1c62921ee69ad72f3a2eb8bcf8e06cf1ad0d1

RUN apk add --no-cache icu-dev libxml2-dev libzip-dev linux-headers && \
    docker-php-ext-install intl soap mysqli sockets xml zip

# Composer
# renovate: datasource=github-tags depName=composer/composer versioning=semver
ENV COMPOSER_VERSION="2.11.2"
RUN curl -sfL https://getcomposer.org/installer | php -- --install-dir=/usr/bin --filename=composer && \
    chmod +x /usr/bin/composer && \
    composer self-update --clean-backups ${COMPOSER_VERSION}

### OpenSwoole
COPY --from=openswoole-builder /usr/local/lib/php/extensions/ /usr/local/lib/php/extensions/
RUN touch /usr/local/etc/php/conf.d/openswoole.ini && \
    echo 'extension=openswoole.so' > /usr/local/etc/php/conf.d/zzz_openswoole.ini

# Redis
# phpredis 6.3.0 (latest release) does not compile on PHP 8.6: it still uses INI_STR, INI_INT,
# zval_dtor, zval_is_true and XtOffsetOf, which 8.6 removed. Pinned to a develop commit that builds.
# Once a release supports 8.6 (6.4.0 is in preparation), switch to that tag and restore the
# Renovate annotation used in phpstan-8.6 (datasource=github-tags depName=phpredis/phpredis).
ENV PHP_REDIS_VERSION="dev-develop#a6ce1e60b3e81ce3b25174aa5aaefd5590dc64fd"
RUN --mount=type=bind,from=pie-installer,source=/pie,target=/usr/local/bin/pie \
    apk add --no-cache --virtual .php-pie-deps libtool pcre-dev $PHPIZE_DEPS && \
    pie install "phpredis/phpredis:${PHP_REDIS_VERSION}" && \
    docker-php-ext-enable redis.so

WORKDIR /app
