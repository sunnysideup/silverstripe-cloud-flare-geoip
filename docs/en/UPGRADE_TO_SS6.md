# Upgrading `sunnysideup/cloud-flare-geoip` to Silverstripe CMS 6

## Dependencies

### ⚠️ BREAKING CHANGE: Silverstripe 4 and 5 are no longer supported

`silverstripe/framework` is now constrained to `^6.0` (was `^4.0 || ^5.0`). Projects on SS4/SS5 must stay on the previous release of this module.

### ⚠️ BREAKING CHANGE: `sunnysideup/geoip` removed from `require`

The `sunnysideup/geoip` requirement (`5.x-dev`) has been dropped because it has no SS6-compatible branch yet. It is now listed only under `suggest`.

`Sunnysideup\CloudFlare\Api\CloudFlareGeoIP` extends `Sunnysideup\Geoip\Geoip`.

**🚨 CRITICAL REVIEW REQUIRED: Without `sunnysideup/geoip` installed, this module will cause a fatal error when `CloudFlareGeoIP` is loaded. Do not deploy until this is resolved.**

Follow-up:
- Once an SS6-compatible version of `sunnysideup/geoip` exists, run `composer require sunnysideup/geoip:dev-main` (or the released version), then restore it in this module's `require`.
- Alternatively, remove the dependency on `Geoip` from `CloudFlareGeoIP`.

## Code review items

### 🚨 Suspect config class name in `CloudFlareGeoIP`

**🚨 CRITICAL REVIEW REQUIRED: `src/Api/CloudFlareGeoIP.php` calls `Config::inst()->get('CloudFlareGeoip', ...)`. This is not a valid class name and is probably a pre-existing bug. Config lookups may silently return nothing. Verify the intended class (likely `CloudFlareGeoIP::class`) and update the call.**

No code changes were made for this in the upgrade.

## Housekeeping

- `composer.json`: `extra` changed from `[]` to `{}` (valid JSON object). The file was also reindented to 4 spaces; no functional impact.
- `.gitignore`: added `.agents/`.
