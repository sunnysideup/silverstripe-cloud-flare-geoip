# Breaking changes: 5 -> main

Compared: `5` (4dd412c) -> `main` (094e6cd), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 and `sunnysideup/geoip` `dev-main`. The default country code config lookup also changed.

## Breaking changes

### PHP

- `Sunnysideup\CloudFlare\Api\CloudFlareGeoIP`: the fallback default country code is now read from config under the class name `CloudFlareGeoIP::class`. Before, it was read under the string `'CloudFlareGeoip'`.
  - Likely break: a `default_country_code` value set in YAML or code for the old key `CloudFlareGeoip` is no longer picked up. The fallback then comes out empty or different.
  - Fix: set `default_country_code` on `Sunnysideup\CloudFlare\Api\CloudFlareGeoIP` in your config.

### Configuration

- See the PHP item above: config for the old `CloudFlareGeoip` key is no longer read (unconfirmed whether any sites used it).

### Composer

- `silverstripe/framework` changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites can no longer install this branch. Upgrade to Silverstripe 6 first.
- `sunnysideup/geoip` changed from `5.x-dev` to `dev-main`. Make sure your project's stability settings and other constraints allow `dev-main`.
