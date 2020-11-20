
## Need help in dynamic SSR (**Set the dynamic meta tags and JSON-ld from API for google crawl and social share** )

_locally run must be with port:4200 http://localhost:4200  other ports may lead to api cors issue_

when I run the app as SSR or Prerender all the component with static content (Static component in the current app are **Home, free-behavior-assessment**)  
it generates rendered a page with all the content, SEO tags, and JSON-ld structure

### Example of static content component (**Home**)

![](https://user-images.githubusercontent.com/18119357/99192462-ce9d7200-2794-11eb-961a-157cab266a26.png)

### Rendered page source for ** HomeComponent **

[home rendered page](https://github.com/ubihacks/fourlead-ssr/blob/master/rederd_page_example/index.html)

![](https://user-images.githubusercontent.com/18119357/99192525-1fad6600-2795-11eb-9f8d-e988701759f5.png)

But when it came to a component in which we get dynamic content from API ( Dynamic content component in the current app are in jobs module **job-list, job-detail**)

it generates the page with no dynamic content or SEO tags etc

### Example of dynamic content (**JobDetailComponent**)

![](https://user-images.githubusercontent.com/18119357/99193156-f7276b00-2798-11eb-98a6-4cadd387cd0d.png)

### Rendered page source **JobDetailComponent**

[job detail rendered page](https://github.com/ubihacks/fourlead-ssr/blob/master/rederd_page_example/detail/index.html)

![](https://user-images.githubusercontent.com/18119357/99193173-0e665880-2799-11eb-9cce-e44106cdd0fa.png)


What I want to achieve is to render the full app (include the content from extalnal API) on the server-side so that the page can b index on google with dynamic SEO tags and JSON-ld structure
 
Kind Regards  


