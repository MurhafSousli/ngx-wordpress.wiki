Use this directive to get a collection of an endpoint (posts, pages, categories...etc), here is a basic example

```html
<ul wpCollection="posts" [wpArgs]="{ }" (wpResponse)="res = $event">

   <li *ngFor="let post of res.data"> {{ post.title.rendered }} </li>

</ul>
```
We just got a collection of posts!

`WpCollection` fires the request when `WpArgs` is set, and it will fire a new request every time we change it.

___
#### Collection Directive Options:

- `[wpCollection]` desired endpoint, *read more [Endpoints chapter]()*

- `[wpArgs]` query arguments, *read more [Query arguments chapter]()*

- `(wpResponse)` response, `$event": {data, pagination, error}`, *read more [Response chapter]()*

- `(wpLoading)` loading state, `$event: boolean`

moreover this directive has 4 functions that makes it even easier to deal with a collection of posts

```ts
@ViewChild(CollectionDirective) wpCollection;

this.wpCollection.get(args);  // get a new collection of posts
this.wpCollection.more();     // get next page combined with previous ones
this.wpCollection.next();     // get next page
this.wpCollection.prev();     // get prev page 
```
Using any of these functions will result into a new response in `(wpResponse)`, and the template will be updated automatically.
___
#### Get a single post by slug

```html
<div class="single-post" [wpCollection]="endpoint" [wpArgs]="{slug: 'hello-world'}" (wpResponse)="post = $event.data[0]">
     {{post?.title?.rendered}}
</div>
```
___
#### Advanced Example:

Get a collection of posts with a *loading spinner* and a *load more* button

```html
<div wpCollection="posts" [wpArgs]="args" (wpResponse)="onWpResponse($event)" (wpLoading)="loading = $event">

  <ul>
      <li *ngFor="let post of posts">{{post.title()}}</li>
  </ul>
      
  <button (click)="wpCollection.more()">Load more</button>

  <div class="spinner" *ngIf="loading">Loading...</div>
</div>
```
```ts
 @ViewChild(CollectionDirective) wpCollection;
 posts;
 args = {
    per_page: 5,
    _embed: true
 };

 /** Handle WP Response */
 onWpResponse(res) {
    if (res) {
      if (res.error) {
        console.log('[WP posts response]:', res.error);
      }
      if(!res.data.length){
        console.log('[WP posts response]: Empty response!');
      }
      if (res.data) {
        this.posts = res.data;
      }
    }
 }
```
We can still do better, check [WpPost Chapter]() I will put more advanced examples in the future!
