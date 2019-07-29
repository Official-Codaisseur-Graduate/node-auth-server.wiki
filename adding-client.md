## Tutorial - Part 2 - Adding a React Client

In this tutorial we will create a react client which will allow our users to log in with the auth server and request protected data from our previously created API.

In this example, we will be using `implicit` flow because the token exchange is done from a front-channel.

1. First create a react client `create-react-app react-client`.
2. Navigate to the folder and create a `components` folder inside the `src`.
3. Next we need to install the needed module: `npm i oidc-client`.
4. Create a user manager. Navigate to `src/helpers` and create a `UserManager.js` file. Paste the following
```
// Define the configuration of our server
import Oidc from 'oidc-client';

// Define the configuration of our server
const config = {
    authority: "https://codaisseur-auth-provider.herokuapp.com",
    client_id: "react-client-example",
    redirect_uri: "https://your-app-url.com/oidc-signin",
    response_type: "code",
    scope:"openid profile <other scopes>"
};

export default new Oidc.UserManager(config);
```
5. Iside the `src/components` folder create a `LoginComponent.jsx` and paste the following code:

```
import React, { Component } from 'react';

export default class LoginComponent extends Component {

    handleLogin = (e) => {
        e.preventDefault();
        
    }

    render() {
        return (
            <div>
                <button onClick={this.handleLogin}>Login with OAuth Server</button>
            </div>
        )
    }
}

```

6. Next, the UserManager provides a getUser API to know if the user is logged into the JavaScript application. It uses a JavaScript Promise to return the results asynchronously. The returned User object has a profile property which contains the claims for the user. Add this code to detect if the user is logged into the `App.js` file:

```
import React, { Component } from 'react';
import UserManager from './hepers/UserManager';

export default class App extends Component {

  componentDidMount() {
    UserManager.getUser().then(function (user) {
        if (user) {
            console.log("User logged in", user.profile);
        }
        else {
            console.log("User not logged in");
        }
    });
  }

  render() {
    return (
      <div>
        
      </div>
    )
  }
}
```

If you run the application now and open the console, you should successfully see a log indicating that the user is not logged in.

7. Now we need to define our callback component. Inside the components folder create a `Callback.jsx` file and paste the following:
```

```