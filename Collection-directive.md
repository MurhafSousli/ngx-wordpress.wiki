### Collection Directive

Use this directive to get a collection of an endpoint (posts, pages, categories...etc), here is a basic example

```
<ul wpCollection="posts" [wpArgs]="{ }" (wpResponse)="res = $event">

   <li *ngFor="let post of res.data"> {{ post.title.rendered }} </li>

</ul>
```
You just got a collection of posts 🎉

`WpCollection` will fire the request when `WpArgs` is set, and it will fire a new request when it changes.

___
#### `WpCollection` Directive Options

- `[wpCollection]` desired endpoint, *read more [Endpoints chapter]()*

- `[wpArgs]` query arguments, *read more [Query arguments chapter]()*

- `(wpResponse)` response, `$event": {data, pagination, error}`, *read more [Response chapter]()*

- `(wpLoading)` loading state, `$event: boolean`

To get a new response, simply change the `wpArgs`, moreover this directive has 4 functions that makes it even easier for getting collections

```ts
@ViewChild(CollectionDirective) wpCollection;

this.wpCollection.get(args);  // get a new collection of posts
this.wpCollection.more();     // get next page combined with previous ones
this.wpCollection.next();     // get next page
this.wpCollection.prev();     // get prev page 
```
Using any of these functions will result into a new response in `(wpResponse)`, and the template will be updated automatically.

See [Directive Collection usage](https://gist.github.com/MurhafSousli/063e4a374ddf0f7fb87ece5e463c9071) in depth.
