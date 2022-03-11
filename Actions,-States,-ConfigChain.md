There are 3 important concepts to know while configuring the web automator for a task: 

### 1. Actions
These are interactions to be performed on the website, such as clicking a button, typing a text into an input field, pressing the enter key, etc. Currently only **clicks** and **text input** actions are supported. Select boxes will be supported in future, as this requires a different handling in puppeteer.

### 2. States: 
These are the components on the page from which we get the data, in case of the scraper module, or assert a test case, in case of UI testing module (UI testing is not built yet). Currently, only the `innerText` property of DOM elements can be set in state, but there will be a support for other properties such as href, color, data attributes, etc. in the future.

### 3. Config Chain: 
This is an array of actions and states that is internally populated while we configure through the panel. The config chain, which is basically a meta data,  is used by the automator later on to perform the tasks.