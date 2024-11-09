# Installation Guide

This guide covers the installation and setup for the Zstandard plugin and CLI across various platforms.


### Flutter Plugin Installation

1. **Add the Dependency**: In your `pubspec.yaml` file, add the `zstandard` plugin.

```yaml
dependencies:
  zstandard: ^1.4.0        # android   ios   linux   macos   windows   web
```

2. **Web**: The Web platform uses WebAssembly.

Ensure [**zstd.js**](https://github.com/landamessenger/zstandard/raw/refs/heads/master/zstandard_web/blob/zstd.js) and [**zstd.wasm**](https://github.com/landamessenger/zstandard/raw/refs/heads/master/zstandard_web/blob/zstd.wasm) are included in the `web` folder of your Flutter project.
Set up your `index.html` to load the WebAssembly files correctly.

```html
<!DOCTYPE html>
<html>
<head>
  <script src="zstd.js"></script>
</head>
</html>
```

> Include the library inside the `<head>`

### CLI Installation

1. **Add the CLI Package**: For Dart-only projects, add the following to pubspec.yaml:

```yaml
dependencies:
  zstandard_cli: ^1.4.0    #                 linux   macos   windows
```

2. **Run** `dart pub get` to install the CLI.

3. **CLI Commands**: To use the CLI, run:

```bash
dart run zstandard_cli:compress <file> <compression_level>
dart run zstandard_cli:decompress <file.zstd>
```