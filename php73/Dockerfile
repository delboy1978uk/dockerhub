# PHP 7.3.33 is the last 7.3 release (end of life since 2021-12). Its images
# are Debian 11 (bullseye), which has moved to archive.debian.org.
FROM php:7.3.33-fpm

ENV DEBIAN_FRONTEND=noninteractive

RUN sed -i -e 's|deb.debian.org|archive.debian.org|g' -e 's|security.debian.org|archive.debian.org|g' /etc/apt/sources.list
RUN apt-get update
RUN apt-get -y upgrade
RUN apt-get -y --no-install-recommends install apt-utils
RUN apt-get -y --no-install-recommends install g++
RUN apt-get -y --no-install-recommends install imagemagick
RUN apt-get -y --no-install-recommends install libc-client-dev
RUN apt-get -y --no-install-recommends install libcurl4-openssl-dev
RUN apt-get -y --no-install-recommends install libfreetype6-dev
RUN apt-get -y --no-install-recommends install libgd-dev
RUN apt-get -y --no-install-recommends install libicu-dev
RUN apt-get -y --no-install-recommends install libkrb5-dev
RUN apt-get -y --no-install-recommends install libmcrypt-dev
RUN apt-get -y --no-install-recommends install libpng-dev
RUN apt-get -y --no-install-recommends install libxml2-dev
RUN apt-get -y --no-install-recommends install libsnmp-dev
RUN apt-get -y --no-install-recommends install openssl
RUN apt-get -y --no-install-recommends install snmp
RUN apt-get -y --no-install-recommends install wkhtmltopdf
RUN apt-get -y --no-install-recommends install libxslt-dev
RUN apt-get -y --no-install-recommends install zlib1g-dev
RUN apt-get -y --no-install-recommends install libjpeg-dev
RUN apt-get -y --no-install-recommends install libfreetype6-dev
RUN apt-get -y --no-install-recommends install libmagickwand-dev
RUN apt-get -y --no-install-recommends install libmagickcore-dev
RUN apt-get -y --no-install-recommends install libsodium-dev
RUN apt-get -y --no-install-recommends install libzip-dev


RUN docker-php-ext-configure imap --with-kerberos --with-imap-ssl
RUN docker-php-ext-install imap
RUN pecl install imagick-3.7.0
RUN docker-php-ext-install exif
RUN docker-php-ext-install pdo
RUN docker-php-ext-install curl
RUN docker-php-ext-install dom
RUN docker-php-ext-install pdo_mysql
RUN docker-php-ext-install iconv
RUN docker-php-ext-install intl
RUN docker-php-ext-install sodium
RUN docker-php-ext-install hash
RUN docker-php-ext-install phar
RUN docker-php-ext-install snmp sockets session
RUN docker-php-ext-configure gd --with-freetype-dir=/usr
RUN docker-php-ext-configure gd --with-freetype-dir=/usr/include --with-jpeg-dir=/usr/include
RUN docker-php-ext-install gd
RUN docker-php-ext-install xml xmlrpc xsl xmlwriter zip  xmlrpc soap bcmath

# xdebug 3.1 is the last series that supports PHP 7.3
RUN pecl install xdebug-3.1.6
RUN docker-php-ext-enable xdebug imagick


RUN php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
RUN php composer-setup.php --filename=composer
RUN php -r "unlink('composer-setup.php');"
RUN mv ./composer /usr/bin/composer

RUN apt-get clean
RUN rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/*

#COPY ./php.ini /usr/local/etc/php/php.ini
