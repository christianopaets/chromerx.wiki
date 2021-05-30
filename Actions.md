### Create actions

```ts
import {Action} from 'chromerx';

export namespace AuthActins {
    
  export enum TActions {
    Init = '[Auth] Init',
    Login = '[Auth] Login',
    LoginSuccess = '[Auth] Login success'  
  }

  export class Init implements Action {
    readonly type = TActions.Init;
  }

  export class Login implements Action {
    readonly type = TActions.Init;

    constructor(readonly payload: {email: string, password: string}) {
    }
  }

  export class LoginSuccess implements Action {
    readonly type = TActions.Init;

    constructor(readonly payload: {token: string}) {
    }
  }

  export type TAll = Init | Login | LoginSuccess;
}
```