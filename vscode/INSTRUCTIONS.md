
# Installation instructions for VSCode

The syntax highlighter is not in the VSCode package library.

### Download and install

[Get the `.vsix` file here](https://github.com/mlagerberg/todo/releases)

In VSCode, open the Command Palette (`Cmd+Shift+P` / `Ctrl+Shift+P`), choose **Extensions: Install from VSIX...** and select the downloaded file.

### Build

Alternatively, build the extension from source.

```bash
cs todo-highlighter
npx @vscode/vsce package --skip-license
```

This creates `todo-highlighter-<version>.vsix`.
Follow the steps above to install the file in VSCode.

### Usage

Open a `.todo.txt` file in VSCode, you should see an option to select your syntax highlighting extension from the language mode selector in the bottom right corner of the editor window.
