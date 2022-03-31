## composer fails to install some dependencies

If composer.json is missing `allow-plugins`, non-interactive mode will add entries but set them to false. Change the values to `true`.

## Stylelint causes issues when not using webpack-dev-server

If for any reason your build script in package.json starts with `webpack ...` instead of `webpack-dev-server ...`, Stylelint may get lost. To guide it back to its path, change the context in webpack.config.dev.js to the asset source directory.

```
new StylelintPlugin({
  context: path.resolve(__dirname),
}),
```