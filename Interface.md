# Interface

## Results

<!--<img src="https://github.com/Decimation/SmartImage/raw/master/Example search results.png" width="492" height="421">-->

Once the search is complete, the UI shows extensive information about the search results.

**Engine header:**
 - The number of extended results will be shown in parentheses
 - If the result was filtered, `-` will be displayed
 - If the engine is a priority engine, `*` will be displayed

**Result info:**
- **Result**: Most accurate and specific result URL
- **Raw**: Undifferentiated result URL
- **Similarity**: Image similarity (delta)
- **Description**: Image description, caption, etc
- **Site**: Result site*</sup>
- **Artist**: Image artist*</sup>
- **Characters**: Character(s) in the image*</sup>
- **Source**: Image source*</sup>
- **Resolution**: Image resolution

*</sup> This metadata is usually only for anime or related image results (i.e. *SauceNao*, *IQDB*, *TraceMoe*, etc.)

## Interaction

- Press the result number to open the **Result** URL in your browser.
  - Hold down **Ctrl** to download the result. Ensure **Result** points to an image (direct link), otherwise you will download raw page data.
  - Hold down **Alt** to show more info and results. Certain engines will return multiple results; those can be viewed using this option.
  - Hold down `Ctrl` and `Alt` to open the **Raw** URL in your browser. This is useful if you want to view the original search page yourself.