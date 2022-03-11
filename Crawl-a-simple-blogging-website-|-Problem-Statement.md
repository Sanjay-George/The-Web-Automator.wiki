## Mission, should you choose to accept:

Let's crawl a simple blog. You can find [the repo here](https://github.com/Sanjay-George/next-js-blog). It's a simple blog built with `nextJS`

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
      "name": "Yet Another Lorem Ipsum",
      "data": {
        "heading": "Yet Another Lorem Ipsum",
        "date": "January 2, 2020",
        "content": "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut..."
      }
    }, 
    { "name": "", "data": {} }, 
    { "name": "", "data": {} }
  ]
}
      
```

**Find the [step-by-step solution here](https://github.com/Sanjay-George/Web-Automator/wiki/Crawl-a-simple-blogging-website-%7C-Solution-using-Web-Automator)**





