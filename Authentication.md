### Requirements:
  
  - **Install [JSON Basic Authentication](https://github.com/WP-API/Basic-Auth).**
   *You have to download and upload it manually to your WordPress site.*
  - **Install [JWT Authentication for WP-API](https://wordpress.org/plugins/jwt-authentication-for-wp-rest-api/).**
   *Available at the plugins store*
  - **Install [WP REST User](https://wordpress.org/support/plugin/wp-rest-user) if you want to enable user registration.**
   *Available at the plugins store*

```ts
import { WpAuth, WpAuthRef } from '@ngx-wordpress/core';

@Component({
  selector: 'app-auth-page'
})
export class AuthPageComponent {

  @WpAuth()
  auth: WpAuthRef;

  signIn(username: string, password: string) {
    this.auth.signIn(username, password).subscribe();
  }

  signOut() {
    this.auth.signOut().subscribe();
  }
}
```

## WpAuthRef API

| Name                           | Description                                  |
| ------------------------------ | -------------------------------------------- |
| **state**                      | *Stream that emits auth state*               |
| **loggedIn**                   | *Stream that emits the logged in state*      |
| **user**                       | *Stream that emits the logged in user data*  |
| **loading**                    | *Stream that emits auth loading state*       |
| **error**                      | *Stream that emits auth errors*              |
| **signIn(username, password)** | *Sign in*                                    |
| **signOut()**                  | *Sign out*                                   |
| **validateToken()**            | *Check if token still works on the server*   | 