`--engines <engines>`

Sets the search engines to use when searching, delimited by commas. See the above list for possible arguments. 

*Default: `All`*

***

`--priority-engines <engines>`

Sets the priority search engines, delimited by commands. See the above list for possible arguments. Priority search engines are engines whose results will be automatically opened in your browser when searching is complete. For example, if you designate `SauceNao` as a priority engine, then results returned by `SauceNao` will be automatically opened in your browser. 

*Default: `SauceNao`*

***

`--saucenao-auth <api key>`

Configures the SauceNao API key. Register an application [here](https://saucenao.com/user.php), then get your key [here](https://saucenao.com/user.php?page=search-api). If this is configured, **SmartImage** will use the SauceNao API instead of parsing the HTML response.

***

`--imgur-auth <consumer id>`

Configures Imgur API keys. Register an application [here](https://api.imgur.com/oauth2/addclient), then get your ID [here](https://imgur.com/account/settings/apps). If this is configured, **SmartImage** will use Imgur to upload temporary images instead of ImgOps.

***

`--update-cfg`

Updates the configuration file with the supplied command line arguments.