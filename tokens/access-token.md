## Access Toke
n
Access tokens are used as bearer tokens. A bearer token means that the bearer can access authorized resources without further identification. Because of this, it’s important that bearer tokens are protected. If I can somehow get ahold of and “bear” your access token, I can masquerade as you. They are basically credentials used to access protected resources. Tokens represent specific scopes and duration of access, granted by the resource owner, and enforced by the resource server and authorization server.

These tokens usually have a short lifespan (dictated by its expiration) for improved security. That is, when the access token expires, the user must authenticate again to get a new access token limiting the exposure of the fact that it’s a bearer token.

Although not mandated by the OIDC spec, JWTs are used for access tokens as (among other things) the expiration is built right into the token.

The access token provides an abstraction layer, replacing different authorization constructs (e.g., username and password) with a single token understood by the resource server. This abstraction enables issuing access tokens more restrictive than the authorization grant used to obtain them, as well as removing the resource server's need to understand a wide range of authentication methods.

Access tokens can have different formats, structures, and methods of utilization (e.g., cryptographic properties) based on the resource server security requirements. OIDC specifies a `/userinfo` endpoint that returns identity information and must be protected. Presenting the access token makes the endpoint accessible.