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