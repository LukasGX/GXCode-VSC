# GXCode for Visual Studio Code

Language support for GXCode (`.gxc`) files.

## Features

- **Syntax highlighting** for keywords, types, classes, functions, strings, numbers, operators, comments, and the `#ns` and `using` directives. Unknown escape sequences in strings are marked as invalid.
- **Comment toggling** for line comments (`// ...`) and block comments (`/// ... ///`).
- **Bracket matching** for `{}`, `[]` and `()`.
- **Auto-closing** of `{}`, `[]` and `""`.
- **Folding** of block comments whose `///` markers are on their own lines.

The extension covers editing only. It does not include the GXCode compiler.

## Usage

Open any file with the `.gxc` extension. If a file is not detected automatically, run **Change Language Mode** from the Command Palette and choose **GXCode**.

Requires Visual Studio Code 1.116.0 or newer.

## Development

1. Clone the [repository](https://github.com/LukasGX/GXCode-VSC) and open it in VS Code.
2. Press `F5` to open a window with the extension loaded.
3. Open a `.gxc` file in that window. After changing the grammar or language configuration, reload the window to see the result.

The grammar is in `syntaxes/gxc.tmLanguage.json`, and the comment, bracket and folding rules are in `language-configuration.json`.

## Issues

Report bugs and missing syntax on [GitHub](https://github.com/LukasGX/GXCode-VSC/issues).

## License

MIT
