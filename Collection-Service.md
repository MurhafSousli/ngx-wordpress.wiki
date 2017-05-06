Use **WpService** to get a collection of posts, here is a basic example

```ts
  constructor(public wp: WpService) { }

  ngOnInit() {
     this.wp.collection().posts().get(args).subscribe((res: CollectionResponse) => {
        // Handle the response here
     });
  }
```
#### Collection Service Options:

```ts
 const collection = <CollectionService>this.wp.collection().endpoint(endpoint);

 collection.posts().get(args)  // get a new collection of posts
 collection.posts().more()     // get next page combined with previous ones
 collection.posts().next()     // get next page
 collection.posts().prev()     // get prev page 
```

Advanced Example

```ts
  constructor(public wp: WpService) { }

  ngOnInit() {
     // create instance of `CollectionService` so you can use it again for getting more posts. 
     this.collection = <CollectionService>this.wp.collection().endpoint(endpoint);
  }

  /** Get collection of items */
  get(args) {
     this.collection.get(args).subscribe((res: CollectionResponse) => {
        // ... 
     });
  }

  more() {
     this.collection.more().subscribe((res: CollectionResponse) => {
        // res.data here is combined with any previous posts requests
        // ... 
     });
  }
```

#### Note:

```ts
// These are the same
 this.wp.collection().posts().get(args)
 this.wp.collection().endpoint('posts').get(args)
 this.wp.collection().endpoint('/wp-json/wp/v2/posts/').get(args)
```


