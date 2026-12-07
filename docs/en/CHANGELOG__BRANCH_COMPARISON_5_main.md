# Breaking changes: 5 -> main

Compared: `5` (4dd412c) -> `main` (46ed418), generated 2026-12-07.

## Summary

The module now requires Silverstripe framework 6 and `sunnysideup/geoip` `dev-main`. The default country code config lookup also changed.

## Breaking changes

### PHP

- `Sunnysideup\CloudFlare\Api\CloudFlareGeoIP`: the fallback for an empty country code used to read config from the string `'CloudFlareGeoip'`. It now reads it from `CloudFlareGeoIP::class` (`Sunnysideup\CloudFlare\Api\CloudFlareGeoIP`).
  - What may break: `default_country_code` set under the old key `CloudFlareGeoip` is no longer picked up by this fallback.
  - Fix: set `default_country_code` in YAML under `Sunnysideup\CloudFlare\Api\CloudFlareGeoIP`.

### Configuration

- Same change as above: config for `default_country_code` must be set on the fully qualified class name `Sunnysideup\CloudFlare\Api\CloudFlareGeoIP`.

### Composer

- `silverstripe/framework` constraint changed from `^4.0 || ^5.0` to `^6.0`. Silverstripe 4 and 5 sites can no longer install this branch. Upgrade to Silverstripe 6 first.
- `sunnysideup/geoip` constraint changed from `5.x-dev` to `dev-main`. Your project must be able to resolve `dev-main` of that package (stability settings and any aliases or other constraints on it may need adjusting).
