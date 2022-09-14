## Import and export database dump

Import: `docker compose exec mysql mysql -u"root" -p"password" wordpress < dump-import.sql`

Export: `docker compose exec mysql mysqldump -u"root" -p"password" wordpress > dump-export.sql`

## Update PHP, nginx and Node

Edit the corresponding Dockerfile, build the image and change version in .env. When changing the major version of Node, also change `"engines"` in package.json.

An example on how to update PHP to 8.1:

1. Search [Docker Hub](https://hub.docker.com/_/php/tags) for a tag. Alpine version is recommended.
1. Change version on the first line in dev/php/Dockerfile. For example `FROM php:8.0.14-fpm-alpine3.15` to `FROM php:8.1.2-fpm-alpine3.15`
1. Change image tag in dev/init.sh. For example `docker build . -f "$(pwd)/dev/php/Dockerfile" -t rig/php:8.1.2`
1. Change version in docker-compose.yml
```
services:
  ...
  php:
    image: rig/php:8.1.2
```
1. Check Composer version in dev/php/Dockerfile, on line `COPY --from=composer:2.2.5 /usr/bin/composer /usr/local/bin/composer`
1. Test the build by running `dev/init.sh`