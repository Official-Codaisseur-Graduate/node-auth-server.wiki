## Auth Server Features

Our server comes packed with features, some of them already enabled and some need more configuration to get it working. As part of this project we only enabled the basic required features to actually make the our oidc server work as expected. These are some basic features already enabled in our server:

- Allow for user registration via an endpoint. Users are being added and retrieved from a PostgreSQL database located on heroku.
- Multiple response types depending on the resource provider's requirements.
- Static registration of Clients.
- Static registration of scopes and claims.
- Multiple client type support.


## Future Features
This is a list of desired future implementations for our server

- [ ] Dynamic client registration. All clients should be able to be dynamically added to a Database.
- [ ] Dynamic scopes and claims registration. Should also be added to a database.