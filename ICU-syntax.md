# Supported syntax

intlc supports most common [ICU syntax](https://unicode-org.github.io/icu/userguide/format_parse/messages/) with some optional extras.

## Plaintext

```icu
Hello, world!
```

Anything not included in brace-denoted interpolations is parsed as plaintext. Escaping is supported as per the [ICU 4.8+ spec](https://unicode-org.github.io/icu/userguide/format_parse/messages/#quotingescaping).

## Strings

```icu
{name}
```

String interpolations don't require an explicit type annotation.

## Numbers

```icu
{age, number}
```

:negative_squared_cross_mark: Number skeletons are not yet supported.

## Dates & times

```icu
{today, date, medium}: {now, time, short}
```

A format is required. Valid values are `short`, `medium`, `long`, and `full`.

:negative_squared_cross_mark: Date and time skeletons are not yet supported.

## Selects

```icu
A {day, select, Friday {great} Monday {less great} other {}} day
```

:star2: Unlike other implementations targeting TypeScript, intlc will output a string literal union if a wildcard (`other`) is not provided.

## Plurals

```icu
{numStars, plural, one {# person likes} other {# people like}} intlc
```

Both `plural` and `selectordinal`, representing cardinal and ordinal pluralization respectively, are supported. The `#` shorthand syntax to reference the same interpolated value is supported.

:star2: Unlike other implementations targeting TypeScript, intlc will output a number literal union if a wildcard (`other`) is not provided. This is only supported and semantically reasonable with cardinal `plural`.

## Callbacks

```icu
Hello <bold>{name}</bold>
```
The above example compiles a little differently depending upon the targeted backend. With a `ts` backend `bold` will be `string -> string`, whereas with a `tsx` backend it will be `ReactElement -> ReactElement`.

## :star2: Booleans

```icu
{isSubscribed, boolean, true {Manage} false {Subscribe}}
```

The `boolean` type is in practice similar to `select` with `true` and `false` cases, particularly in intlc where a wildcard is not required. Its addition is simply to avoid the need to cast `boolean` to `'true' | 'false'` at call sites.

