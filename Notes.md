- **SmartImage** may trigger an antivirus warning when first running. This is because **SmartImage** dynamically creates and runs batch files to add its context menu entry. Unfortunately this seems to be the only way to add context menu entries (for now).

- **SmartImage** must be added to the system PATH (*`%PATH%`*) environment variable, otherwise context menu integration will not work. **SmartImage** will automatically do this for you. Otherwise, you can read about how to manually do this [here](https://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10).

- **SmartImage** uploads temporary images using _ImgOps_ (the uploaded images are automatically deleted after 2 hours). _Imgur_ can also be used, but you must register an Imgur application client.

- Some functions use hacky solutions (like dynamically creating a registry key file to install context menu integration). This is temporary until I can find better approaches, but it should work in the meantime.