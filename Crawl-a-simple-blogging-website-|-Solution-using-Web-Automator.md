## Configuration 
First thing to do is to set up the server, containing the core logic of the automator, and the client repositories [as mentioned in the README](https://github.com/Sanjay-George/Web-Automator#installation-and-set-up). Once done, let's do the following: 

1. Click the Add button to add a new crawler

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
4. Since we need to get to the article details page by clicking on the links of each article, we need to configure a **click action** on these links. **Right click** while hovering over the link to open the context menu shown below (a yellow border appears when we hover over any element to help with the selection)
![image](https://user-images.githubusercontent.com/10389062/157650422-1422605b-c9a5-411a-921d-a56762e12b4b.png)

5. Select `Configure Action`

6. We'll detail the use of each input field in another wiki. For now, let's configure the action as shown below. It's **important** to check `Select Similar elements` in order to automatically select all article links on the page, since we don't wanna keep adding actions manually every time! You can see all similar links highlighted in orange color.
![image](https://user-images.githubusercontent.com/10389062/157651033-c593bea9-bbe6-47ad-929d-b4302c28b251.png)

7. Click the `Configure` button. This should create an **action** in the **configChain**

8. Go to the article details page by clicking on the link of any article. The **configChain** persists through navigation, so let's not worry about losing existing configuration.

9. On the article details page, hover over any data component, ie., heading, date, or content paragraph. Right click and select `Configure State`.
![image](https://user-images.githubusercontent.com/10389062/157653240-6d92b658-e3b1-425f-aa4c-b8c0116ae3d8.png)

***

10. Configure the state as shown below. State is basically a collection of key-value pairs. More detailed explanation of the fields will be in another wiki.

![image](https://user-images.githubusercontent.com/10389062/157654779-88a35e09-569f-42f0-ac77-4e9e518a37cd.png)

* Use the `add` button to add more key values (we have 3 key-values on the page: heading, date, and content).

* Use the `edit` button next to the `value` input box to select the element to scrape data from.

* There's no need for `select similar` here since there's only 1 heading, 1 date, and 1 content paragraph.

11. Click on the `Configure` button. 

12. We are done with the configuration. Close the chromium browser.

13. We can check the DB to see what the configChain looks like. Should look something like below
![image](https://user-images.githubusercontent.com/10389062/157655874-a372f649-dd3f-476d-9936-d5b5408d5a97.png)

## Running the Crawler
In the Web Automator Panel, click the `play` button to run the crawler. The crawler will run and store the data in `./data` folder. A screen recording will be captured and stored in `./captures` folder.

![image](https://user-images.githubusercontent.com/10389062/157656388-6280ac78-bc71-4de1-807e-e7737f49b64d.png)

That's it! It might be a bit complicated, at first, to get used to configuring actions and states. But, with a bit of practice, we essentially have a powerful automator that can be configured entirely by using panels. 


