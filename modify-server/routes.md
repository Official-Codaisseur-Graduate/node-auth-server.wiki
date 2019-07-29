## Adding Custom Routes

In this section we will explore how to change the default oidc routes of our auth server.

### OIDC Config File
In our source folder, under the support folder `src/support` we can find the `oidc.config.js` file that defines all of our server's configuration properties. Some properties are not shown, and that indicates that the OIDC server is using the default values. 

> For more information about the default values [check this link (code)](https://github.com/panva/node-oidc-provider/blob/v5.x/lib/helpers/defaults.js) or the [oidc-provider documentation](https://github.com/panva/node-oidc-provider/blob/v5.x/docs/configuration.md#configuration-options) where you can see all the default configurations of the [oidc-provider](https://github.com/panva/node-oidc-provider/).

### Default Routes
The [default routess](https://github.com/panva/node-oidc-provider/blob/v5.x/docs/configuration.md#routes) of our oidc auth server are as follows:
```
{ 
    authorization: '/auth',
    certificates: '/certs',
    check_session: '/session/check',
    device_authorization: '/device/auth',
    end_session: '/session/end',
    introspection: '/token/introspection',
    registration: '/reg',
    revocation: '/token/revocation',
    token: '/token',
    userinfo: '/me',
    code_verification: '/device' 
  }
```

### Changing the Routes
Inside this config file, we will need to add a new object type property with our routes and their new paths just like above. Feel free to implement the routes you wish but bare in mind that any modifications to these values, should be communicated to any APIs using our services.