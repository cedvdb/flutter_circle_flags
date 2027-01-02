# circle_flags

A collection of circular country flags. 

## Demo

to view all flags https://hatscripts.github.io/circle-flags/gallery

<img src="https://hatscripts.github.io/circle-flags/flags/br.svg" width="48">
<img src="https://hatscripts.github.io/circle-flags/flags/cn.svg" width="48">
<img src="https://hatscripts.github.io/circle-flags/flags/gb.svg" width="48">
<img src="https://hatscripts.github.io/circle-flags/flags/id.svg" width="48">
<img src="https://hatscripts.github.io/circle-flags/flags/in.svg" width="48">
<img src="https://hatscripts.github.io/circle-flags/flags/ng.svg" width="48">
<img src="https://hatscripts.github.io/circle-flags/flags/ru.svg" width="48">
<img src="https://hatscripts.github.io/circle-flags/flags/us.svg" width="48">

## Usage

```dart

// use a valid country code
CircleFlag('us');
CircleFlag('fr');
CircleFlag(Flag.US);

// some regions and the European Union have a flag too
CircleFlag('es-ct');
CircleFlag(Flag.ES_CT);
CircleFlag('eu');
```

# Preloading

You might want to preload images for a smoother list scrolling experience:

```dart
CircleFlag.preload(['fr', 'us']);

// or await it to know when the flags are ready to be painted
await CircleFlag.preload(Flag.values);
```

Flags are read from the `DefaultAssetBundle` of the given `context`, or from
`rootBundle` when there is none. To preload from a bundle of your own, pass it:

```dart
await CircleFlag.preload(['fr', 'us'], assetBundle: myAssetBundle);
```

Iso codes are case insensitive, `'us'`, `'US'` and `Flag.US` all show the same
flag.

# Overwriting or adding custom flags

You can replace a flag, or add one that is missing, from your own app:

1. Create the folder `packages/circle_flags/assets/svg/` at the root of your app,
   next to `pubspec.yaml`.
2. Add your svg files to it, named after the code in lower case. For example
   `sa.svg` replaces the flag of `CircleFlag('sa')` and `us-ca.svg` adds
   `CircleFlag('us-ca')`. Use square svgs, `CircleFlag` takes care of the shape.
3. Declare the folder in the `pubspec.yaml` of your app:

```yaml
flutter:
  assets:
    - packages/circle_flags/assets/svg/
```

Every other flag still comes from this package. Flags that you add have no `Flag`
constant, use their code instead.

# Contributing & issues

Bugs and feature requests go to <https://github.com/cedvdb/flutter_circle_flags/issues>,
see [CONTRIBUTING.md](CONTRIBUTING.md) for how to set up the project, run the
checks and release.

Flags live in `assets/svg/`, one `<code>.svg` file per flag; that directory is
the source of truth and `lib/src/flag.dart` is generated from it. Never edit
`lib/src/flag.dart` by hand, instead add or change the asset and run:

```bash
dart run tool/generate_flag.dart
```
