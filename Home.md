<p align="center">
  <img height="200px" width="200px" style="text-align: center;" src="https://cdn.rawgit.com/MurhafSousli/ngx-wordpress/1b8cec0a0412eb098545fdb3df5e85d824e4408b/assets/logo.svg">
  <h1 align="center">Angular WordPress Module</h1>
</p>

This library is designed to make it easy for your Angular app to request specific resources from a WordPress site.

___

[![npm](https://img.shields.io/npm/v/ngx-wordpress.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ngx-wordpress)
[![Build Status](https://travis-ci.org/MurhafSousli/ngx-wordpress.svg?branch=master)](https://travis-ci.org/MurhafSousli/ngx-wordpress)
[![npm](https://img.shields.io/npm/l/express.svg?maxAge=2592000)](/LICENSE)

## Getting started

Install it with npm

`npm install --save ngx-wordpress`


## Usage

Import **WordpressModule** in the root module

```ts
import { WordPressModule } from 'ngx-wordpress';

@NgModule({
imports: [
    // ...
    WordPressModule.forRoot('https://example.com')
  ]
})
```
Now the module points to your WordPress site

___
There is two options for getting resources in WordPress API, **Collection** and **Model**

 - Collection is used to:
   - Get an array of items.
   - Get a single post by slug.

 - Model is used to:
   - Get a single item by **ID**.
   - Post a new item by **ID**.
   - Delete an item by **ID**.
   - Update an existing item by **ID**.

#### Getting data

This library offers 2 options: 

 - Get data right from the template using the **directive** (Recommended)
 - Get data using the **service**

You can use the directive or the service. 

 - Getting collection of items using [CollectionDirective](https://github.com/MurhafSousli/ngx-wordpress/wiki/Collection-directive) or [WpService](https://github.com/MurhafSousli/ngx-wordpress/wiki/Collection-service)
 - Getting single item by id using [ModelDirective](https://github.com/MurhafSousli/ngx-wordpress/wiki/Model-directive) or [WpService](https://github.com/MurhafSousli/ngx-wordpress/wiki/Model-service)

#### Posting data

Use [WpService](https://github.com/MurhafSousli/ngx-wordpress/wiki/Model-service)

