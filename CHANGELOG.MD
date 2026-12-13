
# Changelog

## [1.0.1] - 2026-12-13

### Fixed

- Corrected invalid monetary device classification for P5MIN and Predispatch price forecast sensors.
- Standardised all price sensors to use the measurement state class without a monetary device class.

### Changed

- Updated repository documentation and issue tracker references.
- Updated integration code ownership.

### Compatibility

- Existing integration domain and entity IDs retained.
- No changes to API endpoints, polling frequency, forecast processing or control functionality.

### Known issues and planned improvements

- Missing forecast values may be represented as zero.
- Non-finite price values require explicit validation.
- Price source attribution requires correction.
- Market interval freshness and publication latency require validation.
- Forecast vintage archival and PostgreSQL integration remain planned.
