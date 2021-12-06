# Useful links
- https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Last-Modified
  - Check in what cases this works to see if the website as been updated at all (could be a simple flag to skip a website)

- https://realpython.com/beautiful-soup-web-scraper-python/
  - Tutorial on webscraping in Python using Beautiful Soup

- https://www.selenium.dev/documentation/
  - For JS-heavy websites we might need to use a proper browser for scraping - selenium allows this

# Notes

## Static vs. dynamic sites
- can we assume that all content we're scraping is static?
- could we run into trouble because of JavaScript?
  - ie., some sites may require JS to even get to the content - we need to check this for all websites


## Potential edge cases to keep in mind
- Bank has one big PDF with different types of policies, but later splits it into different documents. How to manage this on our side?
- Policy is moved to a different location and we catch an exception during scraping. Do we alert Bank Track in this case?


## Thinking out loud
- Banks have docs for different kinds of policies, i.e. an energy policy and a human rights policy. So how do we match old energy policy to new energy policy to diff check?
- Can we mimic google search, with a set of keywords? Or is this out of scope. 