## Import and export a database dump

You may need to manually replace the site URL when importing a dump.

Import: `docker compose exec mysql mysql -u"root" -p"password" wordpress < dump-import.sql`

Export: `docker compose exec mysql mysqldump -u"root" -p"password" wordpress > dump-export.sql`

## Update PHP, Node or nginx

Edit Dockerfile, build the image and change version in .env. When changing node major version, also change `"engines"` in package.json

An example on how to update PHP to 8.1:

1. Create a directory local/php81
1. Search [Docker Hub](https://hub.docker.com/) for a suitable tag. Alpine version is recommended.
1. Copy Dockerfile from another directory. Change version on the first line. For example `FROM php:8.0.14-fpm-alpine3.15` to `FROM php:8.1.2-fpm-alpine3.15`
1. Change Dockerfile path and image tag in dev-init.sh to point to the new directory. For example `docker build . -f "$(pwd)/local/php81/Dockerfile" -t rig/php:8.1.2`
1. Change PHP_VERSION in .env and .env.local
1. Also check if composer should be updated. In that case change the version on line `COPY --from=composer:2.2.5 /usr/bin/composer /usr/local/bin/composer`
1. Test the build by running `./dev-init.sh`