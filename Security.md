# Introduction
This topic is talking about [O]RBAC mechanism implemented in this application. This is the far most complex feature.

There are two security levels:
- URL access (easy part)
- Resource access

# URL access
This security levels are only there to segregate "types" of users, like admin and simple users for sample.
This a RBAC, top-level URL pattern filter. Users are associated to roles, and permissions are associated to roles.
A permission give access to an URL (a pattern) for a specific HTTP method. As ligoj follows the REST best practices, `GET` would grant a read-only access to the application. Whereas `POST`, `PUT` and `DELETE` methods grant a write access.
All roles and permissions can be updated at runtime with immediate apply. You can manage this from [/#/system/role](http://localhost:8080/ligoj/#/system/role) and [/#/system/user](http://localhost:8080/ligoj/#/system/user)


For this real time URL access, the system uses EhCache. So, if you want to update theses authorizations directly in the database, without using REST services, invalidate `authorizations` cache there [/#/system/cache](http://localhost:8080/ligoj/#/system/cache)

# Resource access

This security level gives read or write access with propagation option to a resource for another resource.

## Terms

Many terms are used in this documentations and the definitions will make the lighter further explanations: 
* User: a user defined in the system
* Principal: The current authenticated user.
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

Behaviors:
* All delegates are applied at real time.
* A receiver gets the permission for all containers inside the associated delegate's container.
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

Additional security obfuscation:
* An existing resource but not visible for the principal is exactly reported as a non-existing resource
* A visible read-only resource updated by the principal is refused and reported in logs as an attempt

Relevant IAM resources:
* GroupResource
* UserOrgResource
* CompanyResource
* AbstractContainerResource
