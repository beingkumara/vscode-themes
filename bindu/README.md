# Bindu

![Bindu](https://raw.githubusercontent.com/beingkumara/vscode-themes/main/screenshots/bindu-python.png)

![Bindu Dark](https://raw.githubusercontent.com/beingkumara/vscode-themes/main/screenshots/bindu-dark-python.png)

One background, one ink, one dot of colour: your cursor.

*Bindu* means dot.

- **Names you define** are bold.
- **Code** is plain ink.
- **Keywords, punctuation and comments** are quieter. Comments are also handwritten.
- **Indentation** is a grid of dots, one for each space.

Red, green and amber appear only for errors, warnings and changes. Search results are tinted with the cursor colour. Your terminal keeps its own muted colours.

Comes in light (**Bindu**) and dark (**Bindu Dark**).

## Font

**[Download Bindu Mono](https://github.com/beingkumara/vscode-themes/raw/main/fonts/bindu-mono.zip)**, unzip it and install the four font files.

Made to be used with **Bindu Mono**. VS Code themes cannot carry a font inside them, so install the font files on your computer first, then restart VS Code.

Bindu also hides the minimap. To change any of this, or if the font or dots do not appear, use these settings:

```json
"editor.fontFamily": "'Bindu Mono', 'Cascadia Code', Menlo, Consolas, monospace",
"editor.renderWhitespace": "boundary",
"editor.guides.indentation": false,
"editor.minimap.enabled": false
```

### Using it with Dhoop Chhaon

Each theme sets its own default font, and VS Code uses only one of them. If you install both, disable the one you are not using, or add the settings above to choose for yourself.
