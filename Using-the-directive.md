## Collection Directive

Use this directive to get a collection of data (posts, pages, categories...) 

Check this out
```
<ul wpCollection="posts" [wpArgs]="{ }" (wpResponse)="res = $event">

   <li *ngFor="let post of res.data"> {{ post.title.rendered }} </li>

</ul>
```
You just got a collection of posts 😃

`WpCollection` will fire the request when `WpArgs` is set, and it will fire a new request when it changes.

### `WpCollection` Directive Options

- `[wpCollection]` the endpoint, *read more [Endpoints chapter]()*

- `[wpArgs]` the query arguments, *read more [Query arguments chapter]()*

- `(wpResponse)` the response for the query, `$event": {data, pagination, error}` *read more [Response chapter]()*

- `(wpLoading)` the loading state, `$event: boolean`

- Use the `@ViewChild(CollectionDirective)` to access to that specific directive functions e.g. `get()`, `more()`, `prev()`, `next()` 

See [Directive Collection usage](https://gist.github.com/MurhafSousli/063e4a374ddf0f7fb87ece5e463c9071) in depth.


 - Get a single post by Slug
```ts
<div class="single-post" [wpCollection]="endpoint" [wpArgs]="{slug: 'hello-world'}" (wpResponse)="single = $event.data[0]">
  <h1 [innerHtml]="single?.title?.rendered"></h1>
</div>
```

<a name="modelDir">

**For model:**

 - Get a single post by ID
```ts
<div class="single-post" [wpModel]="endpoint" [wpId]="29043" (wpResponse)="single = $event.data">
  <h1 [innerHtml]="single?.title?.rendered"></h1>
</div>
```
