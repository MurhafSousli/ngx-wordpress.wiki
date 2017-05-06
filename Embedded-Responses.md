Usually we display a post, you want to display its featured image, categories, tags, author and comments. 
But by default WP API returns only the Id references for these properties, and you will have to request each one of them individually.

Embedded responses are very useful to reduce the amount of HTTP requests. you will get all the information you need in one response.

Embedding is triggered by setting the `_embed: true` in args, check [Linking and Embedding](https://developer.wordpress.org/rest-api/using-the-rest-api/linking-and-embedding/)

It's highly recommended to use it with [WpPost](https://github.com/MurhafSousli/ngx-wordpress/wiki/WpPost-class) class which makes it easy to access these properties