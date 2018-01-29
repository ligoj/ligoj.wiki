# Introduction
This topic is talking about RBAC mechanism implemented in this application. This is the far most complex feature.

There are two security levels:
- URL access (easy part)
- Resource access

# URL access
This security levels is only there to segregate "types" of users, like admin and simple users for sample.
This a RBAC, top-level URL pattern filter. Users are associated to roles, and permissions are associated to roles.
A permission give access to an URL (a pattern) for a specific HTTP method. As ligoj follows the REST best practices, `GET` would grant a read-only access to the application. Whereas `POST`, `PUT` and `DELETE` methods grant a write access.
All roles and permissions can be updated at runtime with immediate apply. You can manage this from [/#/system/role](http://localhost:8080/ligoj/#/system/role) and [/#/system/user](http://localhost:8080/ligoj/#/system/user)


For this real time URL access, the system uses EhCache. So, if you want to update theses authorizations directly in the database, without using REST services, invalidate `authorizations` cache there [/#/system/cache](http://localhost:8080/ligoj/#/system/cache)

# Resource access
This security level gives read or write access with propagation option to a resource for another resource.
## Basics
Terms:
* User: a user defined in the system
* Principal: The principal authenticated user
* Group: A set of users of users. A group can be within another groups. A user can be member of any number of groups. Note that a group may not be empty depending on the underlining IAM provider, but a virtual and invisible user may be kept to handle empty groups.
* Company: A set of users. A company can be within another a single commpany. A user is member of exactly one company.
* Container: Company or group
* Tree: An abstract hierachical path. (todo) A bit difficult to explain for now.
* Resource: Container, user or a tree
* Delegate: Is a read permission given to a receiver for a container. 
* * A receiver can be any resource
* * There is a "write" flag allowing to write in this container. 
* * There is also a "admin" flag allowing to the receiver to share this delegate to another visible resource

Bahaviors:
* A delegate receiver get the permission for all containers inside the associated delegate's container.
* All delegates are applied at real time
* A container is visible for a principal if it exists at least one delegate to this principal for this container or it's parent container.
* An user is visible for a principal if it exists at least one delegate to this principal for a company this user belongs to.
* To determinate the set of related delegates of the principal, match is:
* * Either the receiver is the principal himself
* * Either the receiver is a group the principal is member of, directly or not
* * Either the receiver is a company the principal is member of, directly or not




