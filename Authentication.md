### Basic Authentication

Install and activate [Basic-Auth Plugin](https://github.com/WP-API/Basic-Auth)

```ts
this.wpService.auth().basic('username', 'password')
  .subscribe((user: WpUser) => {
     // ...
  });
```

### Cookies Authentication

```ts
this.wpService.auth().cookies()
  .subscribe((user: WpUser) => {
     // ...
  });
```