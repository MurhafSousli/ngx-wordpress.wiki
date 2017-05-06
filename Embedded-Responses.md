Usually when displaying a post, you want to display post's featured image, categories, tags, author and comments. 
But the normal post response has only the Id references which you will have to request each one of them individually.

Embedded responses are very useful to reduce the amount of HTTP requests. you will get all the information you need in one response.

Embedding is triggered by setting the `_embed: true` in args, check [Linking and Embedding](https://developer.wordpress.org/rest-api/using-the-rest-api/linking-and-embedding/)

It's highly recommended to use it with [WpPost](https://github.com/MurhafSousli/ngx-wordpress/wiki/WpPost-class) class which makes it easy to access these properties