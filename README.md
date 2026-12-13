## Salix, a minimal Hugo theme based on hugo-theme-mini.

![](https://github.com/Bouni/hugo-theme-salix/blob/72a882efe69fc921cfe4cab3aa82a3b3a2fd5add/Screenshot.png)

The original theme can be found here: https://github.com/nodejh/hugo-theme-mini


## Light / dark mode

The navigation bar has a toggle to switch between light and dark mode. A visitor's choice is stored in their browser.

For visitors who haven't picked a mode yet, `params.defaultTheme` sets which one they see:

| Value  | Behaviour                                                  |
| ------ | ---------------------------------------------------------- |
| `auto` | Follow the visitor's OS setting (`prefers-color-scheme`). Default. |
| `light`| Always start in light mode.                                |
| `dark` | Always start in dark mode.                                 |

```toml
[params]
  defaultTheme = "dark"
```
