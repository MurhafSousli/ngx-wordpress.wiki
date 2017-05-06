<p align="center">
  <img height="200px" width="200px" style="text-align: center;" src="https://cdn.rawgit.com/MurhafSousli/ngx-wordpress/1b8cec0a0412eb098545fdb3df5e85d824e4408b/assets/logo.svg">
  <h1 align="center">Angular WordPress Module</h1>
</p>

This library is designed to make it easy for your Angular application to request specific resources from a WordPress install.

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
Now you have the module points to your WordPress site, and it has 2 options for getting the data: 

 - Get the data right from the template using a **Directive** (Recommended)
 - Get the data using the service