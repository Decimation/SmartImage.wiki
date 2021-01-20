### Search Engines

Search engines to use when searching.

`--engines <engines>`

Sets the search engines to use when searching, delimited by commas. See the above list for possible arguments. 

*Default: `All`*

***

### Priority Engines

Priority search engines are engines whose results will be automatically opened in your browser when searching is complete. For example, if you designate `SauceNao` as a priority engine, then results returned by `SauceNao` will be automatically opened in your browser. 

`--priority-engines <engines>`

Sets the priority search engines, delimited by commands. See the above list for possible arguments.

*Default: `Auto`*

***

### SauceNao API

The API key to use for *SauceNao*.

`--saucenao-auth <api key>`

Configures the SauceNao API key. Register an application [here](https://saucenao.com/user.php), then get your key [here](https://saucenao.com/user.php?page=search-api). If this is configured, **SmartImage** will use the SauceNao API instead of parsing the HTML response.

*Default: `null`*

***

### Imgur API

The API key to use for *Imgur*.

`--imgur-auth <consumer id>`

Configures Imgur API keys. Register an application [here](https://api.imgur.com/oauth2/addclient), then get your ID [here](https://imgur.com/account/settings/apps). If this is configured, **SmartImage** will use Imgur to upload temporary images instead of ImgOps.

*Default: `null`*

***

### Filtering

If enabled, results below a specific threshold will not be opened in the browser. The similarity threshold is unique for each engine.

For instance, if `TraceMoe` is a priority engine and its best result is `< 87%`, its result will not be opened in the browser. Or, for instance, if 
the priority engine is set to `Auto` and the best overall result is below the engine that returned the best result is below its engine-specific threshold, its result will not be opened in the browser.

`--filter-results <true/false>`

*Default: `True`*

***

### Update config

Update the config file with the current settings.

`--update-cfg`

Updates the configuration file with the supplied command line arguments.