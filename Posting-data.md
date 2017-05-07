In order to add/edit/delete items in WP API, the user needs to be authenticated, check [authentication chapter](https://github.com/MurhafSousli/ngx-wordpress/wiki/Authentication)

Once you are logged in you can use these functions from the service:

```ts
//add a new post
wp.model().posts().add(body);

//update a post by id
wp.model().posts().update(id, body);

//delete a post by id
wp.model().posts().delete(id);
```