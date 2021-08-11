# Settings
**SmartImage** is highly customizable.

| Setting | Description |
|--|--|
| Search engines | Engines to use when searching. |
| Priority engines | Engines whose results are opened in the browser.|
| Filtering | Hides low-quality and unsuccessful results. |
| Notification | Displays a toast notification with result information once the search is completed.|
| Notification image | Includes a preview image in the toast notification. |
| Context menu | Integrates **SmartImage** into the context menu (right-click menu). |

These settings can be configured in different ways:

- The main menu
- The command line

# Behavior

Configuration is loaded in this order:
1. Configuration file (`SmartImage.cfg`)
2. Command line parameters (if specified)

Therefore, command line parameters have precedence over the config file. For example, if the config file designates  `SauceNao` as a priority engine but the command line argument `-pe Iqdb` is specified, `Iqdb` will take precedence.

This can be useful when you want to run a search with certain settings but want to keep your personalized configuration intact.