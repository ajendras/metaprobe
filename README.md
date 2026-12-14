<div align="center">

<img src="./assets/banner.svg" alt="MetaProbe" width="100%">

# MetaProbe

**Extract, analyze and sanitize EXIF, IPTC & XMP metadata in PHP with built-in privacy scanning, sanitization and CLI.**

</div>

[![License](https://img.shields.io/github/license/ajendras/metaprobe?style=for-the-badge&color=1a2a44)](LICENSE)
![PHP](https://img.shields.io/badge/PHP-8.2+-1a2a44?style=for-the-badge&logo=php&logoColor=white)
[![Stars](https://img.shields.io/github/stars/ajendras/metaprobe?style=for-the-badge&logo=github&color=00c4b4)](https://github.com/ajendras/metaprobe/stargazers)
[![Last Commit](https://img.shields.io/github/last-commit/ajendras/metaprobe?style=for-the-badge&color=1a2a44)](https://github.com/ajendras/metaprobe)
[![CI](https://img.shields.io/github/actions/workflow/status/ajendras/metaprobe/ci.yml?style=for-the-badge&label=CI)](https://github.com/ajendras/metaprobe/actions/workflows/ci.yml)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-22c55e?style=for-the-badge)](CONTRIBUTING.md)

## Why

PHP web apps regularly process user images yet lack a unified, security-first tool to extract metadata without leaking GPS, device fingerprints or author info. Existing solutions are either outdated, limited to EXIF, or miss sanitization. MetaProbe targets developers building media managers, upload pipelines, forensic tools and AI-augmented image workflows.

## Demo

<p align="center"><img src="./assets/demo.svg" alt="MetaProbe demo" width="760"></p>

## Features

- **Unified Extraction** — one call reads EXIF, IPTC and XMP from JPEG, PNG, TIFF, WebP, AVIF and HEIC
- **GPS Decoder** — converts DMS coordinates to decimal with Google Maps link generator (`src/Gps.php`)
- **Privacy Scanner** — flags risky fields and returns a numeric safety score via `SecurityReport`
- **Smart Sanitizer** — rewrites images stripping PII while preserving quality, copyright and color profiles (GD + Imagick fallback)
- **Steganography Detector** — analyzes LSB patterns in pixel data and flags statistically unusual randomness
- **Rich CLI** — `probe` and `batch` commands with JSON output, pretty tables and verbose reporting (`bin/metaprobe`, `ProbeCommand`, `BatchCommand`)
- **Structured Reports** — `Metadata` DTO with `toArray()`, `toJson()`, typed getters and `getPrivacyScore()`
- **Reader Interface** — pluggable readers (`ReaderInterface`, `ExifReader`, `ImagickReader`, `IptcReader`, `XmpReader`)
- **Batch CLI** — directory scanning with Symfony ProgressBar, per-image reports and CSV summary export
- **PSR-15 Middleware** — auto-sanitization for uploaded images in any modern PHP framework (`ImageSanitizationMiddleware`)
- **Zero-config Core** — depends only on PHP extensions (`ext-exif`, `ext-xml`, `ext-gd`); optional Symfony Console for the CLI

## Quick start

```bash
composer require ajendras/metaprobe
```

```php
<?php

require_once 'vendor/autoload.php';

use MetaProbe\MetaProbe;

$metadata = MetaProbe::probe('photo.jpg');
$report   = MetaProbe::scan('photo.jpg');

echo $metadata->toJson();

if ($gps = $metadata->getGps()) {
    echo "\nGoogle Maps: " . $gps->getGoogleMapsUrl();
}

echo "\nPrivacy Score: " . $report->getScore() . "/100\n";

if ($report->hasSteganographyRisk()) {
    echo "\n⚠️  Potential steganography detected (unusual LSB patterns)\n";
}
```

The CLI is automatically available:

```bash
php bin/metaprobe probe sample.jpg --format=pretty
```

### Using the sanitization middleware

Automatically strip PII from uploaded images in any PSR-15 compatible framework (Slim, Laminas Mezzio, Symfony, etc.):

```php
<?php

use MetaProbe\Middleware\ImageSanitizationMiddleware;

// Register on any PSR-15 compatible app/pipeline (e.g. Slim)
$app->add(new ImageSanitizationMiddleware());

// Or enable strict mode to throw a RuntimeException if sanitization fails
$middleware = new ImageSanitizationMiddleware(throwOnFailure: true);
$response   = $middleware->process($request, $handler);
```

## Usage

### Facade usage (recommended)

```php
use MetaProbe\MetaProbe;

$metadata = MetaProbe::probe(__DIR__ . '/uploads/image.jpg');
$report   = MetaProbe::scan(__DIR__ . '/uploads/image.jpg');

$exif = $metadata->getExif();
if (!empty($exif['Camera'])) {
    echo "Camera: " . $exif['Camera'];
}

if ($gps = $metadata->getGps()) {
    echo "GPS: " . (string) $gps;
    echo "\nMap: " . $gps->getGoogleMapsUrl();
}

echo "\nSafety: " . $report->getScore() . "/100";

if ($report->hasSteganographyRisk()) {
    echo "\n⚠️ Steganography risk: unusual LSB patterns detected";
}
```

### Standalone steganography check

```php
$stego = MetaProbe::detectSteganography('image.jpg');
if (!empty($stego['risks'])) {
    echo "Steganography risks: " . implode(', ', $stego['risks']);
}
```

See `examples/basic-usage.php` for more.

## Roadmap

See [CHANGELOG.md](CHANGELOG.md) and the [project homepage](https://ajendras.github.io/metaprobe/).

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) first. Good first issues are listed in the [issue tracker](https://github.com/ajendras/metaprobe/issues).

## License

MIT © ajendras. See [LICENSE](LICENSE).

If this project helps you, a ⭐ helps others find it.
