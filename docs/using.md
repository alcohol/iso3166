---
layout: default
permalink: /using
title: Using league/iso3166
---

## Using league/iso3166

### Interface

The following methods are provided by the `League\ISO3166\ISO3166DataProvider` interface.
Each lookup returns the matching country as an array with `name`, `alpha2`, `alpha3`,
`numeric` and `currency` keys:

``` php
[
    'name' => 'Netherlands',
    'alpha2' => 'NL',
    'alpha3' => 'NLD',
    'numeric' => '528',
    'currency' => [
        'EUR',
    ],
]
```

Lookups are case-insensitive. A lookup also matches when the given value is the
beginning of a value in the dataset, and the first matching entry is returned.
For example, `name('Nether')` returns the Netherlands entry. Use `exactName()`
on the `ISO3166` class (see below) when a partial name must not match.

**Lookup data by name:**

``` php
$data = (new League\ISO3166\ISO3166)->name('Netherlands');
```

**Lookup data by alpha2 code:**

``` php
$data = (new League\ISO3166\ISO3166)->alpha2('NL');
```

**Lookup data by alpha3 code:**

``` php
$data = (new League\ISO3166\ISO3166)->alpha3('NLD');
```

**Lookup data by numeric code:**

``` php
$data = (new League\ISO3166\ISO3166)->numeric('528');
```

The numeric code is a string of three digits, so codes with leading zeroes
keep them: `numeric('004')` returns Afghanistan.

### Exceptions

A malformed argument, such as an alpha2 code that is not two letters, throws
`League\ISO3166\Exception\DomainException`. A well-formed argument that does
not exist in the dataset throws `League\ISO3166\Exception\OutOfBoundsException`.
Both implement `League\ISO3166\Exception\ISO3166Exception`, so they can be
caught together:

``` php
try {
    $data = (new League\ISO3166\ISO3166)->alpha2('XX');
} catch (League\ISO3166\Exception\ISO3166Exception $e) {
    // malformed input, or no matching country
}
```

### Additional methods on `ISO3166`

The `League\ISO3166\ISO3166` class provides a few methods that are not part of
the `ISO3166DataProvider` interface.

**Lookup data by exact name** (case-insensitive, but no partial matches):

``` php
$data = (new League\ISO3166\ISO3166)->exactName('Netherlands');
```

**Get the whole dataset:**

``` php
$countries = (new League\ISO3166\ISO3166)->all();
```

**Iterate over the dataset**, keyed by alpha2 code by default, or by one of
the `ISO3166::KEY_NAME`, `ISO3166::KEY_ALPHA2`, `ISO3166::KEY_ALPHA3` and
`ISO3166::KEY_NUMERIC` constants:

``` php
foreach ((new League\ISO3166\ISO3166)->iterator() as $alpha2 => $country) {
    // $alpha2 is e.g. 'NL', $country is the country array shown above
}
```

The class also implements `Countable` and `IteratorAggregate`, so `count()`
and a plain `foreach` over the object work as well.

### Name aliases

Some commonly used country names differ from the ISO 3166-1 name. Wrap the
provider in `League\ISO3166\ISO3166WithAliases` to resolve aliases such as
`United States`, `USA`, `Russia` or `South Korea` in `name()` lookups:

``` php
$iso3166 = new League\ISO3166\ISO3166WithAliases(new League\ISO3166\ISO3166);
$data = $iso3166->name('USA'); // United States of America
```

The other lookup methods are passed through to the wrapped provider unchanged.

### Custom dataset

Pass an array of country entries to the `ISO3166` constructor to replace the
default dataset. Each entry must have the same shape as the entries returned
by the lookup methods:

``` php
$iso3166 = new League\ISO3166\ISO3166([
    [
        'name' => 'Netherlands',
        'alpha2' => 'NL',
        'alpha3' => 'NLD',
        'numeric' => '528',
        'currency' => ['EUR'],
    ],
]);
```
