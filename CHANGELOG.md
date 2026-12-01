# Change Log

All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [unreleased]

* Changed: php-cs-fixer is now a regular dev dependency instead of an isolated install in `tools/`

## [4.7.1] - 2026-11-02

* Fixed: `alpha2()`, `alpha3()` and `numeric()` now reject input with a trailing newline (e.g. `"NL\n"`) with a `DomainException` instead of reporting it as not found ([#135])

## [4.7.0] - 2026-11-02

* Changed: Antarctica lists BYN instead of the withdrawn BYR ([#130])
* Changed: Zimbabwe also lists ZWG ([#130])
* Changed: Bhutan also lists INR; Haiti, British Indian Ocean Territory and Panama also list USD, per the ISO 4217 list ([#130])
* Changed: Cuba no longer lists the withdrawn CUC ([#130])
* Added: `Nauru` alias for `Naoero` in `ISO3166WithAliases`

## [4.6.0] - 2026-11-02

* Added: `League\ISO3166\Exception` marker interface, implemented by every exception thrown by this library
* Deprecated: `League\ISO3166\Exception\ISO3166Exception`, catch `League\ISO3166\Exception` instead (it will be removed in 5.0)
* Changed: allow PHPUnit 10, 11 and 12 next to 9 for development, tests use attributes and static data providers
* Changed: upgraded PHPStan to 2.x, tightened `Guards` assertions (`non-empty-string` / `numeric-string`) and iterator generics
* Changed: php-cs-fixer uses `@PER-CS` instead of `@PSR2`
* Changed: CI only runs on pushes to `main` and on pull requests, with read-only permissions, concurrency, `composer validate` and a single coverage upload; dropped the `prefer-lowest` jobs (there are no runtime dependencies, so they only downgraded dev tools)
* Fixed: branch alias now points at `dev-main`
* Fixed: README badges point at `alcohol/iso3166` ([#131])

## [4.5.1] - 2026-10-26

* Changed: replaced withdrawn ISO 4217 currency codes for Curaçao, Mauritania, Sao Tome and Principe, Sierra Leone, Sint Maarten and Venezuela ([#129])

## [4.5.0] - 2026-08-27

* Changed: renamed Nauru to Naoero

## [4.4.0] - 2026-01-02

* Changed: Bulgaria adopted the EUR on 2026-01-01 ([#121])
* Changed: added `@throws` PHPDoc tags ([#119])

## [4.3.3] - 2025-06-05

* Updated: added USA to aliases
* Fixed: Turkey spelling ([#116])

## [4.3.2] - 2024-10-10

* Updated: added XK for Kosovo ([#101])
* Changed: added types for private properties

## [4.3.1] - 2023-09-11

* Updated: alias for Congo ([#96])

## [4.3.0] - 2023-06-05

* Added: added `exactName` ([#95])

## [4.2.1] - 2023-01-31

* Changed: Croatia adopted the EUR on 2023-01-01

## [4.2.0] - 2023-01-23

* Added: a dataprovider with often requested aliases ([#76])

## [4.1.0] - 2022-09-07

* Changed: lookup is now unicode-safe ([#78]) and allows partial (prefix) matches ([#74])

## [4.0.0] - 2021-10-22

* Changed: added return types ([#63] & [#65])

## [3.0.0] - 2020-12-05

* Deprecated: dropped support for PHP < 7.3
* Added: support for PHP 8

## [2.1.5] - 2020-01-29

* Changed: added a common ISO3166Exception interface ([#53]).

## [2.1.4] - 2019-10-23

* Changed: update currency for Estonia to EUR.

## [2.1.3] - 2019-09-25

* Changed: update currency for Latvia to EUR.

## [2.1.2] - 2019-03-14

* Changed: update short names of Eswatini and Macedonia.

## [2.1.1] - 2018-07-17

* Changed: Swaziland was renamed to Eswatini.

## [2.1.0] - 2018-01-02

* New: can now lookup by `name` ([#44]).

## [2.0.0] - 2017-05-11

* Changed: renamed `getBy<Identifier>` methods to `<identifier>` ([#29]).
* Changed: renamed `getAll` to `all` ([#29]).
* Changed: renamed `listBy` to `iterator` ([#29]).
* Changed: `ISO3166` and `DataValidator` are now `final` ([#24]).
* Changed: support for PHP 5.5.x has been dropped ([#23]).
* Changed: `get()` method has been removed ([#19]).
* Changed: `currency` key in default dataset entries is now always an array ([#15]).
* New: `ISO3166` now implements `Countable` interface ([#18]).
* New: can now replace default dataset by injecting a new one into `ISO3166` through the constructor ([#18]).
* New: `getBy[Alpha2,Alpha3,Numeric]` now throw `InvalidArgumentException` if anything other than a string is passed in ([#18]).

## [1.0.1] - 2016-07-01

* Changed: updated Antarctica currencies ([#6]).
* Deprecated: the `get()` method has been deprecated and will be removed in a future release ([#12]).

## [1.0.0] - 2016-06-30

* New: initial release of `league/iso3166`.

[unreleased]: https://github.com/alcohol/iso3166/compare/4.7.1...HEAD
[4.7.1]: https://github.com/alcohol/iso3166/compare/4.7.0...4.7.1
[4.7.0]: https://github.com/alcohol/iso3166/compare/4.6.0...4.7.0
[4.6.0]: https://github.com/alcohol/iso3166/compare/4.5.1...4.6.0
[4.5.1]: https://github.com/thephpleague/iso3166/compare/4.5.0...4.5.1
[4.5.0]: https://github.com/thephpleague/iso3166/compare/4.4.0...4.5.0
[4.4.0]: https://github.com/thephpleague/iso3166/compare/4.3.3...4.4.0
[4.3.3]: https://github.com/thephpleague/iso3166/compare/4.3.2...4.3.3
[4.3.2]: https://github.com/thephpleague/iso3166/compare/4.3.1...4.3.2
[4.3.1]: https://github.com/thephpleague/iso3166/compare/4.3.0...4.3.1
[4.3.0]: https://github.com/thephpleague/iso3166/compare/4.2.1...4.3.0
[4.2.1]: https://github.com/thephpleague/iso3166/compare/4.2.0...4.2.1
[4.2.0]: https://github.com/thephpleague/iso3166/compare/4.1.0...4.2.0
[4.1.0]: https://github.com/thephpleague/iso3166/compare/4.0.0...4.1.0
[4.0.0]: https://github.com/thephpleague/iso3166/compare/3.0.0...4.0.0
[3.0.0]: https://github.com/thephpleague/iso3166/compare/2.1.5...3.0.0
[2.1.5]: https://github.com/thephpleague/iso3166/compare/2.1.4...2.1.5
[2.1.4]: https://github.com/thephpleague/iso3166/compare/2.1.3...2.1.4
[2.1.3]: https://github.com/thephpleague/iso3166/compare/2.1.2...2.1.3
[2.1.2]: https://github.com/thephpleague/iso3166/compare/2.1.1...2.1.2
[2.1.1]: https://github.com/thephpleague/iso3166/compare/2.1.0...2.1.1
[2.1.0]: https://github.com/thephpleague/iso3166/compare/2.0.0...2.1.0
[2.0.0]: https://github.com/thephpleague/iso3166/compare/1.0.1...2.0.0
[1.0.1]: https://github.com/thephpleague/iso3166/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/thephpleague/iso3166/compare/64bae4f00dbd5679b9a36c54c37af73d5deb5be1...1.0.0

[#135]: https://github.com/alcohol/iso3166/pull/135
[#131]: https://github.com/alcohol/iso3166/pull/131
[#130]: https://github.com/alcohol/iso3166/issues/130
[#129]: https://github.com/thephpleague/iso3166/pull/129
[#121]: https://github.com/thephpleague/iso3166/pull/121
[#119]: https://github.com/thephpleague/iso3166/pull/119
[#116]: https://github.com/thephpleague/iso3166/issues/116
[#101]: https://github.com/thephpleague/iso3166/issues/101
[#96]: https://github.com/thephpleague/iso3166/pull/96
[#95]: https://github.com/thephpleague/iso3166/pull/95
[#78]: https://github.com/thephpleague/iso3166/pull/78
[#76]: https://github.com/thephpleague/iso3166/pull/76
[#74]: https://github.com/thephpleague/iso3166/pull/74
[#65]: https://github.com/thephpleague/iso3166/pull/65
[#63]: https://github.com/thephpleague/iso3166/pull/63
[#53]: https://github.com/thephpleague/iso3166/pull/53
[#44]: https://github.com/thephpleague/iso3166/issues/44
[#29]: https://github.com/thephpleague/iso3166/issues/29
[#24]: https://github.com/thephpleague/iso3166/issues/24
[#23]: https://github.com/thephpleague/iso3166/issues/23
[#19]: https://github.com/thephpleague/iso3166/issues/19
[#18]: https://github.com/thephpleague/iso3166/issues/18
[#15]: https://github.com/thephpleague/iso3166/issues/15
[#12]: https://github.com/thephpleague/iso3166/issues/12
[#6]: https://github.com/thephpleague/iso3166/issues/6
