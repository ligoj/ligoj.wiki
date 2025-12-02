# Introduction
This topic is talking about [O]RBAC mechanism implemented in this application. This is the far most complex feature.

The ordered implied security levels:
1. [URL access granted by static configuration](#url-access-granted-by-static-configuration)
2. [URL access granted by RBAC](#url-access-granted-by-rbac)
3. [Resource access](#resource-access) granted by ORBAC

# Access and authorization
## URL access granted by static configuration

The security design is based on the `app-ui` container that decides whereas a request is forwarded to `app-api` for the next security level. The final authentication and the authorization are always performed by the `app-api` container.

The decision follows this matrix:

| URL               | Session | API Key | [PreAuth](#pre-authenticated-access) | Login | Auth.     | Response | Notes                                           |
| ----------------- | ------- | ------- | ------------------------------------ | ----- | --------- | -------- | ----------------------------------------------- |
| public            | *       | *       | *                                    | *     | *         | `200`    | Whitelisted page                                |
| /rest/*           | Yes     | *       | *                                    | *     | Granted   | `200`    | Authorization is checked by `app-api`           |
| /rest/*           | No      | No      | Not configured                       | *     | Refused   | `401`    | Unauthorized by `app-api`                       |
| /rest/*           | No      | Invalid | Not configured                       | KO    | *         | `403`    | API key refused by `app-api`                    |
| /rest/*           | No      | Valid   | Not configured                       | OK    | Granted   | `200`    | API key and authorization accepted by `app-api` |
| /rest/*           | No      | Valid   | Not configured                       | OK    | Refused   | `200`    | Unauthorized by `app-api`                       |
| /rest/*           | No      | Valid   | Not configured                       | OK    | Refused   | `200`    | Unauthorized by `app-api`                       |
| /login-by-api-key | No      | Valid   | Not configured                       | OK    | Is admin  | `200`    | Only administrators can use this feature        |
| /login-by-api-key | No      | *       | *                                    | OK    | Not admin | `302`    | Redirection to login form or OAuth page.        |
| (other)           | Yes     | *       | *                                    | *     | Granted   | `200`    | Private, not `/rest` Authorized by `app-api`    |
| (other)           | No      | *       | Not configured                       | *     | Refused   | `403`    |                                                 |
| (other)           | No      | *       | Missing                              | *     | *         | `401`    |                                                 |
| (other)           | No      | *       | Invalid                              | KO    | *         | `401`    | Login refused by `app-api`                      |
| (other)           | No      | *       | Valid                                | OK    | Granted   | `200`    | Logged and granted by `app-api`                 |
| (other)           | No      | *       | Valid                                | OK    | Refused   | `403`    | Logged and unauthorized by `app-api`            |

### Pre-authenticated access
A pre-authentication is an authentication performed by a trusted security component between your users and the `app-ui` container. This component forward only trusted request and add specific headers in the forwarded request to the `app-ui` container.
 
The `PreAuth` filter, can be enabled by the arguments `-Dsecurity.pre-auth-principal=${HEADER_PRINCIPAL}` and `-Dsecurity.pre-auth-credentials=${HEADER_CREDENTIAL}` of `app-ui` at launch time only. When these arguments are empty, the `PreAuth` filter is not enabled. When enabled, the corresponding header must be included in the incoming request, otherwise the response will be a `401` error.

You should use the right [plugin-id](https://github.com/ligoj/plugin-id) implementation to get the user details. 

| Property                      | Role                                                                        | Sample                                                |
| ----------------------------- | --------------------------------------------------------------------------- | ----------------------------------------------------- |
| security.pre-auth-principal   | Request header name containing the identity of the authenticated user       | -Dsecurity.pre-auth-principal=SM_USER                 |
| security.pre-auth-credentials | Request header name containing the token to verify                          | -Dsecurity.pre-auth-credentials=SM_TOKEN              |
| security.pre-auth-logout      | Optional logout relative or absolute URL when user reuests to be logged out | -Dsecurity.pre-auth-logout="https://signin.sample.com |

For AWS Cognito placed on an ALB, use [plugin-id-cognito](https://github.com/ligoj/plugin-id-cognito), and these properties:

| Property                      | Value                   |
| ----------------------------- | ----------------------- |
| security.pre-auth-principal   | X-Amzn-Oidc-Identity    |
| security.pre-auth-credentials | X-Amzn-Oidc-Accesstoken |
| security.pre-auth-logout      | (Cognito subdomain)     |

## URL access granted by RBAC
This security levels are only there to segregate "types" of users, like administrators and simple users for sample.
This is a RBAC, top-level URL pattern filter. Users are associated to roles, and permissions are associated to roles.
More information about this security level is available [there](https://github.com/ligoj/bootstrap/wiki/Security).

This access is dynamical, configuration is stored in a persistent database.

## Resource access
This security level gives read or write access with propagation (GRANT) option to a resource for another resource. This level can be augmented by a [plugin-id](https://github.com/ligoj/plugin-id) or a IAM provider such as [plugin-iam-node](https://github.com/ligoj/plugin-iam-node).

### Terms
Many terms are used in this documentations and the definitions will make the lighter further explanations: 
* User: a user defined in the IAM system
* Principal: The current authenticated user.
* System Administrator: A user (IAM or not) having a full API access. See [bootstrap/wiki/Security](https://github.com/ligoj/bootstrap/wiki/Security)
* Group: A set of users of users. A group can be within another groups. A user can be member of any number of groups. Note that a group may not be empty depending on the underlining IAM provider, but a virtual and invisible user may be kept for empty groups.
* Company: A set of users. A company can be within another a single company. A user is member of exactly one company.
* Container: Company or group.
* Node: A service, tool or tool instance, see the Subscription documentation.
* Tree: An abstract hierarchical path. (to-do) A bit difficult to explain for now...
* Resource: Container, user, node or a tree.
* Delegate: Is a read permission given to a receiver for a container.
  * A receiver can be any resource. The delegate receiver's type is either "USER", "GROUP" or "COMPANY".
  * There is a "write" flag allowing to write in this container.
  * There is also a "admin" flag allowing to the receiver to share this delegate to another visible resource.
* Project: A team owning a set of subscriptions, see the Subscription documentation
* Project leader: The main contact of the project, and default manager of the project

#### Behaviors:
* All delegates are applied at real time.
* System Administrator can always see and manage any resource.
* A receiver gets the permission for all containers inside the associated delegate's container: inheritance.
* A container is visible for a principal if it exists at least one delegate to this principal for this container or its parent container.
* A user is visible for a principal if it exists at least one delegate to this principal for a company this user belongs to.
* A container is visible for a principal if it exists at least one delegate to this principal for this container or its parent container.
* A container can be created inside another container by a principal if it exists at least one delegate to this principal with a write flag for this parent container.
* A user can be created or updated by the principal if it exists at least one delegate to this principal with a write flag for the user's company.
* A user's group can be added or removed by the principal if it exists at least one delegate to this principal with a write flag for this group.
* The member of a specific group (filter) is visible by the principal if it exists at least one delegate to this principal for this group and if the user is visible by this principal.
* The member of a specific company (filter) is visible by the principal if it exists at least one delegate to this principal for this company and if the user is visible by this principal.
* To determinate the set of related delegates of the principal, the match is:
  * Either the receiver is the principal himself. Type is "USER"
  * Either the receiver is a group the principal is member of, directly or not. Type is "GROUP".
  * Either the receiver is a company the principal is member of, directly or not. Type is "COMPANY".
* A project is visible if there is at least one visible group subscribed by this project or, if the principal user is the team leader.

#### Additional security obfuscation:
* An existing resource but not visible for the principal is exactly reported as a non-existing resource
* A visible read-only resource updated by the principal is refused and reported in logs as an attempt

#### Relevant IAM resources:
* GroupResource
* UserOrgResource
* CompanyResource
* AbstractContainerResource

# Login

The enabled login modes is configured only at launch time of the `app-ui` container with `-Dsecurity=${MODE}` argument. The behavior is described in the blow table:

| Mode        | Implementation                                                | Behavior                                                                           |
| ----------- | ------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `Trusted`   | `org.ligoj.app.http.security.TrustedAuthenticationProvider`   | Login is always accepted, `app-api` container is not involved. Useful for testing. |
| `Rest`      | `org.ligoj.app.http.security.RestAuthenticationProvider`      | `/rest/security/login` is called.                                                  |
| `OAuth2Bff` | `org.ligoj.app.http.security.OAuth2BffAuthenticationProvider` | Login and logout operations are delegated to external OAuth2 identity provider     |

## `/login-by-api-key` Provider

In a browser, whatever the provider selected, the URL `http://localhost:8080/ligoj/login-by-api-key?api-key=API_KEY&api-user=API_USER` bypasses the login process and directly grants a session to the user.

The contraints are:
* The `API_USER` is an administrator, must have at least one API permission `.*`. This feature is only available for administrators.
* The provided `API_KEY` is a valid API key for the `API_USER`.
* The feature must be enabled. `ligoj.security.login-by-api-key` is `false` by default

### Deep dive behavior

Timeline:
- A special authentication provider is placed before the standard provider and listen the `/login-by-api-key` path. This provider only enabled when `ligoj.security.login-by-api-key` is `true`.
- `API_KEY` and `API_USER` query parameters must be present and not empty. If not, a `400` is returned
- The API `/session` endpoint s called with these crdentials in order to check the credentials and to retrieve the permissions of this user. If the call failed, a `401` is returned
- One of the API user permissions must match `pattern=.*` and `method=DELETE`. If not, a `401 is returned`.
- When succeeded, a stateful session is created in WEB container and a `302 /` is returned.




## `OAuth2Bff` Provider

Sample configuration file [application.properties](app-ui/src/main/resources/application.properties)

``` ini
# OAuth2 specific overrides
security = OAuth2Bff
ligoj.security.oauth2.username-attribute = email
ligoj.security.login.url = /oauth2/authorization/keycloak
spring.security.oauth2.client.provider.keycloak.issuer-uri = http://localhost:9083/realms/keycloak
spring.security.oauth2.client.registration.keycloak.provider =  keycloak
spring.security.oauth2.client.registration.keycloak.authorization-grant-type = authorization_code
spring.security.oauth2.client.registration.keycloak.client-id = ligoj
spring.security.oauth2.client.registration.keycloak.client-secret = secret
spring.security.oauth2.client.registration.keycloak.scope = openid
```

Corresponding Keycloak configuration::
- Root URL = http://localhost:8080/ligoj/
- Home URL = http://localhost:8080/ligoj/
- Redirect Login URI: http://localhost:8080/ligoj/login/oauth2/code/keycloak
- Redirect Logout URI: http://localhost:8080/ligoj/oauth2/authorization/keycloak?logout

