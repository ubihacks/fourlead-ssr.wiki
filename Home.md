## Need help in dynamic SSR (**Set the dynamic meta tags and JSON-ld for job detail pages from API for google crawl and social share** )
run App with:  `npm run dev:ssr`
_locally run must be with port:4200 http://localhost:4200  other ports may lead to api cors issue_

when I run the app as SSR or Prerender all the component with static content (Static component in the current app are **Home, free-behavior-assessment**)  
it generates rendered a page with all the content in HTML with **SEO tags**, and **JSON-ld** structure

**Page meta tags**
`
pageTitle = 'Fourlead – A smarter job portal with behavioural assessment ';
  pageKeywords = 'personality test,Jobs in malaysia,career building. Best job portal in malaysia,LinkedIn,jobs,behaviour assessment,pre employment, company culture,organisation culture,workplace culture,office politics,';
  pageDescription = 'Fourlead empowers you to make smarter decisions through transparency. Discover jobs that suit your workplace behavioural style. Sign up now for free!';



  constructor(
    private metaTagService: Meta,
    injector: Injector,
    private seo: SeoService,
    private readonly jsonLdService: JsonLdService,
    private router: Router
  ) {
    super(injector);

    this.seo.generateTags({
      title: this.pageTitle,
      description: this.pageDescription,
      keywords: this.pageKeywords,
      image: 'assets/images/free-behavour-assessment.png',
    });
    this.metaTagService.addTags([
      { name: 'robots', content: 'index, follow' },
    ]);

    const jsonLdObject = this.jsonLdService.getObject('Website', {
      name: 'Fourlead',
      url: 'http://fourlead.com/',
    });
    this.jsonLdService.setData(jsonLdObject);


  }
`

****But when I set meta tags from the API call in my dynamic routes I got them empty.****

The component in which I get dynamic content from API ( Component in jobs module **job-list, job-detail**)

it generates the page with no dynamic content or SEO tags etc(in view page source code)

### Example of dynamic content (**JobDetailComponent**)

![](https://user-images.githubusercontent.com/18119357/99193156-f7276b00-2798-11eb-98a6-4cadd387cd0d.png)

### Rendered page source **JobDetailComponent**

[job detail rendered page](https://github.com/ubihacks/fourlead-ssr/blob/master/rederd_page_example/detail/index.html)

![](https://user-images.githubusercontent.com/18119357/99193173-0e665880-2799-11eb-9cce-e44106cdd0fa.png)


What I want to achieve is to render the full app (include the content from external API) on the server-side so that the page can b index on google with dynamic SEO tags and JSON-ld structure
 
Kind Regards  


