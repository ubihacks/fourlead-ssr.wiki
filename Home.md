## Need help in dynamic SSR (**Set the dynamic meta tags and JSON-ld for job detail pages from API for google crawl and social share** )
run App with:  `npm run dev:ssr`

_locally run must be with port:4200 http://localhost:4200  other ports may lead to api cors issue_

when I run the app as SSR or Prerender all the component with static content (Static component in the current app are **Home, free-behavior-assessment**)  
it generates rendered a page with all the content in HTML with **SEO tags**, and **JSON-ld** structure

![](https://user-images.githubusercontent.com/18119357/100635336-384f7b80-3352-11eb-8ba1-553a46e5ba2e.png)


****But when I set meta tags from the API call in my dynamic routes I got them empty.****

The component in which I get dynamic content from API ( Component in jobs module **job-list, job-detail**)

it generates the page with no dynamic content or SEO tags etc(in view page source code)

### Example of dynamic content (**JobDetailComponent**)

![](https://user-images.githubusercontent.com/18119357/100635595-85335200-3352-11eb-94ff-82a565b140ef.png)

### Rendered page source **JobDetailComponent**

[job detail rendered page](https://github.com/ubihacks/fourlead-ssr/blob/master/rederd_page_example/detail/index.html)

![](https://user-images.githubusercontent.com/18119357/99193173-0e665880-2799-11eb-9cce-e44106cdd0fa.png)


What I want to achieve is to render the full app (include the content from external API) on the server-side so that the page can b index on google with dynamic SEO tags and JSON-ld structure
 
Kind Regards  


