The preferred way to install is via [Composer](https://getcomposer.org).
Add the following line to your `composer.json`s `require` array:

```json
"wcm/avatar" : "dev-master"
```

If you prefer _stable_ releases, please use a Git tag instead of `dev-master`.
Versions are tagged using [semantic versions](http://semver.org/), meaning
that you can use `1.0.*` safely as this will bring all _patches_, but no
feature changes.

If you prefer to live with on the edge, use the `dev` branch and set
the version in your `composer.json` to `dev-dev`.