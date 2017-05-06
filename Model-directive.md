Use this directive to get a single item of an endpoint (posts, pages, categories...) by **ID** 

```html
<div wpModel="posts" [wpId]="14" (wpResponse)="post = $event.data[0]">

  {{post?.title?.rendered}}

</div>
```
We just got a single post by ID

> The model directive fires the request when `wpId` is set, and it will fire a new request every time we change it.
___
#### Model Directive Options:

- `[wpModel]` desired endpoint, *read more [Endpoints chapter](https://github.com/MurhafSousli/ngx-wordpress/wiki/Endpoints)*

- `[wpId]` item's ID

- `[wpArgs]` query arguments, *read more [Query arguments chapter](https://github.com/MurhafSousli/ngx-wordpress/wiki/Query-Arguments)*

- `(wpResponse)` response, `$event": {data, pagination, error}`, *read more [Response chapter]()*

- `(wpLoading)` loading state, `$event: boolean`

___
#### Advanced Example:

Get a single post by ID with a *loading* indicator

```html
<div wpModel="posts" [wpId]="3128" [wpArgs]="args"
    (wpResponse)="onWpResponse($event)" (wpLoading)="loading = $event">

  <div *ngIf="post">
     {{post.title.rendered}}
  </div>

  <div *ngIf="loading">Loading...</div>
</div>
```
```ts
 post;
 args = {
    _embed: true
 };

 /** Handle WP Response */
 onWpResponse(res) {
    if (res) {
      if (res.error) {
        console.log('[WP post response]:', res.error);
      }
      if (!res.data) {
        console.log('[WP post response]: Empty response!');
      } else {
        this.post = res.data;
      }
    }
 }
```
Once you get this, check [WpPost Chapter](https://github.com/MurhafSousli/ngx-wordpress/wiki/WpPost-class)

___
### NOTE
**To get a single post by slug** use the collection directive, check this [example](https://github.com/MurhafSousli/ngx-wordpress/wiki/Collection-directive#get-a-single-post-by-slug)