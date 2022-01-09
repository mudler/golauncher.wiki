Golauncher themes are in plain YAML format, to run golauncher with a theme, run:

```
golauncher --theme <file.yaml>
```

An example theme:

```yaml
Colors:
  background: "#0d0208"
  foreground: "#00ff41"
  primary: "#00ff41"
  inputBackground: "#003b00"
  scrollbar: "#000"
  shadow: "#000"
  selection: "#008f11"
  hover: "#008f11"
Sizes:
  iconInline: 5.0
```

For a list of all available keywords, [see here](https://github.com/andydotxyz/fyne/blob/7e37c42a1748800c042d70b39f8c31d5d545c677/theme/theme.go#L46). For a some examples, see the gallery or the [theme](https://github.com/mudler/golauncher/tree/master/themes) directory.