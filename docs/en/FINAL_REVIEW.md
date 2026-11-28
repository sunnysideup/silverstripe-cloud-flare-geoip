## ⚠️ Upgrade work still to do

- `composer.json` / `src/Api/CloudFlareGeoIP.php`: the class extends `Sunnysideup\Geoip\Geoip`, but `sunnysideup/geoip` was removed from `require` (not SS6 compatible yet). Add it back once a compatible version exists, otherwise the module will fatal on load.
- `src/Api/CloudFlareGeoIP.php`: `Config::inst()->get('CloudFlareGeoip', ...)` uses a non-class name, which is probably a pre-existing bug. Verify the intended config class.

No other SS5-style code, leftover markers or critical security issues were found. No files were changed.
