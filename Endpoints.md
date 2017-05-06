After selecting the type of response (`Collection` or `Model`), we need to select the endpoint.

if you are using the service

```ts
// These are the same
this.wp.collection().posts()
this.wp.collection().endpoint('posts')
this.wp.collection().endpoint('/wp-json/wp/v2/posts/')

this.wp.collection().pages()
this.wp.collection().endpoint('pages')
this.wp.collection().endpoint('/wp-json/wp/v2/pages/')

// for custom post type 
this.wp.collection().endpoint('/wp-json/wp/v2/projects/')
```

**Default Endpoints:**

 - posts
 - pages
 - users
 - categories
 - tags
 - taxonomies
 - statuses
 - comments
 - media