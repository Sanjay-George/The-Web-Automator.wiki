## Mission, should you choose to accept

Let's crawl a simple blog. You can the repo here. It's a simple blog built with nextJS``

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

1. Click on the Add button to add a new crawler

![image](https://user-images.githubusercontent.com/10389062/157644512-db9e5860-eca2-4b15-9752-879f831f51ae.png)

2. In the popup, add the name of the website to be crawled and its url.

![image](https://user-images.githubusercontent.com/10389062/157644691-35c1fa8f-619f-4f3b-94f8-cc19d22235eb.png)

3. Click the `settings` icon to configure the crawler.

![image](https://user-images.githubusercontent.com/10389062/157645010-32a94d14-3721-4456-9de3-050857bbaf25.png)

This will open a chromium browser where we can do further configuration. 

## Theory Time!
There are 2 important concepts that we need to know while configuring a crawler in the web automator. 

**1. Actions:** interactions to perform on the website, such as click, type, press a key, etc.

**2. States:** components on the webpage from which we scrape the data


