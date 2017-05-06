Use this directive to get a single item of an endpoint (posts, pages, categories...) by **ID** 

 - Get a single post by Slug
```ts
<div class="single-post" [wpCollection]="endpoint" [wpArgs]="{slug: 'hello-world'}" (wpResponse)="single = $event.data[0]">
  <h1 [innerHtml]="single?.title?.rendered"></h1>
</div>
```

 > To get a single post by slug, use the collection directive and set `[wpArgs]= { slug: 'post_name' }`