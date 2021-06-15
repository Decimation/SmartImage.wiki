# Engines

Supported search engines and notes:

- <img src="https://saucenao.com/favicon.ico" width="16" height="16"/> [SauceNao](https://saucenao.com/)
  - Multi-service image search
  - **Use case:** Finding sauce, usually artwork
- <img src="https://iqdb.org/favicon.ico" width="16" height="16"/> [IQDB](https://iqdb.org/)
  - Multi-service image search
  - Similar to *SauceNao*
  - **Use case:** Finding sauce, usually artwork
- <img src="https://trace.moe/favicon128.png" width="16" height="16"/> [trace.moe](https://trace.moe/)
  - Multi-database image search
  - **Use case:** Identifying anime from a screenshot
- <img src="http://karmadecay.com/favicon.ico" width="16" height="16"/> [Karma Decay](http://karmadecay.com/)
  - Reddit image search
  - **Disclaimer:** Very slow
- <img src="http://imgops.com/favicon.ico" width="16" height="16"/> [ImgOps](http://imgops.com/)
  - Multi-service image search
  - **Use case:** Performing multiple image operations
  - **Restrictions:** Max upload size is 5MB
- <img src="https://images.google.com/favicon.ico" width="16" height="16"/> [Google Images](https://images.google.com/)
  - General-purpose image search
- <img src="https://tineye.com/favicon.ico" width="16" height="16"/> [TinEye](https://tineye.com/)
  - General-purpose image search
  - Generally better than *Google Images*
- <img src="https://yandex.com/favicon.ico" width="16" height="16"/> [Yandex](https://yandex.com/images/)
  - General-purpose image search
  - **Disclaimer:** Russian
- <img src="https://www.bing.com/favicon.ico" width="16" height="16"/> [Bing](https://www.bing.com/images/)
  - General-purpose image search
- <img src="http://tidder.xyz/favicon.ico" width="16" height="16"/> [Tidder](http://tidder.xyz/)
  - Reddit image search
  - Generally better than *Karma Decay*
- <img src="https://ascii2d.net/favicon.ico" width="16" height="16"/> [Ascii2D](https://ascii2d.net/)
  - Multi-service image search
  - Similar to *SauceNao* and *IQDB*
  - **Use case:** Finding sauce, usually artwork

***

# Config Options

Search engine names and configuration:

| Real Name       | Option Name     |
| --------------- | --------------- |
| (All)           | `All`           |
| (None)          | `None`          |
| (Auto)          | `Auto`          |
| (Artwork)       | `Artwork`       |
| SauceNao        | `SauceNao`      |
| ImgOps          | `ImgOps`        |
| Google Images   | `GoogleImages`  |
| TinEye          | `TinEye`        |
| IQDB            | `Iqdb`          |
| trace.moe       | `TraceMoe`      |
| Karma Decay     | `KarmaDecay`    |
| Yandex          | `Yandex`        |
| Bing            | `Bing`          |
| Tidder          | `Tidder`        |
| Ascii2D         | `Ascii2D`       |

Special options:
 - `All`: Use all available engines
 - `None`: Use no engines<sup>1</sup>
 - `Auto`: Use the best engine result<sup>1</sup>
 - `Artwork`: The engines *SauceNao*, *IQDB*, *Ascii2D*

<sup>1</sup> This option can only be used with priority engine options. They cannot be used for the main search engine options.

## Search Engines

These options are the engines used to perform searches.

## Priority Search Engines

These options are the engines whose results will be opened in your browser. If `Auto` is used, the best result is opened. If `None` is used,
no results will be opened in the browser.
