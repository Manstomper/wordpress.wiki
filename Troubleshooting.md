## Composer fails to install some dependencies

If composer.json is missing `allow-plugins`, non-interactive mode will add entries but set them to false. Change the values to `true`. You may need to add the entries manually.

```
"config": {
  ...
  "allow-plugins": {
    "composer/installers": true,
    "johnpbloch/wordpress-core": true,
    "johnpbloch/wordpress-core-installer": true,
    "ffraenz/private-composer-installer": true,
    "koodimonni/composer-dropin-installer": true,
    ...
  }
},
```