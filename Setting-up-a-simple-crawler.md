## Mission, should you choose to accept:

Let's crawl a simple blog. You can find the repo here. It's a simple blog built with `nextJS`

On the home page, we can see links to various *important and informative* articles.
![image](https://user-images.githubusercontent.com/10389062/157648881-44b0ceca-ccdf-4816-8793-c0a1c8e05042.png)

***

On clicking an article, the corresponding details page opens. Each article has a heading, date of writing, and content paragraphs. 
![image](https://user-images.githubusercontent.com/10389062/157649789-5605ed61-d2d3-4d68-850e-24a5f0aa72e1.png)

***
Let's try to set up a crawler to go to each article page and scrape the data in the form 
```
{
  "articles": [
    {
      "content": {}
    },

  ]
}
```


## Configuration 
Once we are done setting up the Panel and crawler server, do the following: 

1. Click on the Add button to add a new crawler

![image](https://user-images.githubusercontent.com/10389062/157644512-db9e5860-eca2-4b15-9752-879f831f51ae.png)

2. In the popup, add the name of the website to be crawled and its URL.

![image](https://user-images.githubusercontent.com/10389062/157644691-35c1fa8f-619f-4f3b-94f8-cc19d22235eb.png)

3. Click the `settings` icon to configure the crawler.

![image](https://user-images.githubusercontent.com/10389062/157645010-32a94d14-3721-4456-9de3-050857bbaf25.png)

This will open a chromium browser where we can do further configuration. 

## Theory Time!
There are 3 important concepts that we need to know while configuring a crawler in the web automator. 

**1. Actions:** interactions to perform on the website, such as click, type, press a key, etc.

**2. States:** components on the webpage from which we scrape the data

**3. Config Chain:** an array of actions and states that is internally populated while we configure through the panel. The config chain (basically a meta data) is used by the automator later on to perform the task.

## Back to Configuration
4. We need to configure an **action** on the link to each article. **Right click** while hovering over the link to open the context menu shown below (a yellow border appears when we hover over any element, to help with the selection)
![image](https://user-images.githubusercontent.com/10389062/157650422-1422605b-c9a5-411a-921d-a56762e12b4b.png)

5. Select `Configure Action`

6. We'll get into the use of each input field in another wiki. For now configure the action as shown below. It's important to check `Select Similar elements` in order to automatically select all article links on the page, since we don't wanna keep adding actions manually every time! You can see all similar links highlighted in orange color.
![image](https://user-images.githubusercontent.com/10389062/157651033-c593bea9-bbe6-47ad-929d-b4302c28b251.png)

7. Click on the `Configure` button. This should create an **action** in the **configChain**

8. Go to the article details page by clicking on any link. The **configChain** persists through navigation, so let's not worry about losing existing configuration.

9. In the article detail page, hover over any of the data components, ie., heading, date, or content paragraph. Right click and select `Configure State` this time.
![image](https://user-images.githubusercontent.com/10389062/157653240-6d92b658-e3b1-425f-aa4c-b8c0116ae3d8.png)

10. Enter the state configuration as shown below. State is basically a collection of key-value pairs.

![image](https://user-images.githubusercontent.com/10389062/157654779-88a35e09-569f-42f0-ac77-4e9e518a37cd.png)

Use the `add` button to add more key values (we have 3 key-values on the page: heading, date, and content).

Use the `edit` button next to the `value` input box to select the element to scrape data from.

There's no need for `select similar` here since there's only 1 heading, 1 date, and 1 content paragraph.

11. Click on the `Configure` button. 

12. We are done with the configuration. Close the chromium browser.

13. We can check the DB to see what the configChain looks like. Should look something like below
![image](https://user-images.githubusercontent.com/10389062/157655874-a372f649-dd3f-476d-9936-d5b5408d5a97.png)

## Running the Crawler
In the Web Automator Panel, click on the `play` button to run the crawler. The crawler will run and store the data in `./data` folder. A screen recording will be captured and stored in `./captures` folder.

![image](https://user-images.githubusercontent.com/10389062/157656388-6280ac78-bc71-4de1-807e-e7737f49b64d.png)




