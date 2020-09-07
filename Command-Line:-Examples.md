`smartimage --engines All --priority-engines None "image.jpg"`

Runs the program using all search engines and no results will be in the browser.

***

`smartimage --engines SauceNao,ImgOps,GoogleImages --priority-engines SauceNao "image.jpg"`

Runs the program using SauceNao, ImgOps, and Google Images. The best result from SauceNao will be opened in the browser.

***

`smartimage --engines SauceNao,ImgOps,KarmaDecay --priority-engines SauceNao --update-cfg "image.jpg"`

Runs the program using SauceNao, ImgOps, and Karma Decay. The best result from SauceNao will be opened in the browser.
The specified options will be saved to the configuration file.