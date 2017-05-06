### Basic Authentication

Install and activate [Basic-Auth Plugin](https://github.com/WP-API/Basic-Auth)

```ts
this.wpService.auth().basic('username', 'password')
  .subscribe((userr: WpUser) => {
     console.log(user);
  });
```

### Cookies Authentication

```ts
this.wpService.auth().cookies()
  .subscribe((userr: WpUser) => {
     console.log(loggedInUser);
  });
```