### Themes einrichten

```
constructor(options) {
    super(options)

    this.RootTheme = this.getTheme({ type: 'root', name: 'wave' })

    this.Themes = [
        this.RootTheme,
        this.getTheme({ type: 'child', name: 'YOUR_CHILD_THEME_NAME' }, this.RootTheme)
    ]
}
```
