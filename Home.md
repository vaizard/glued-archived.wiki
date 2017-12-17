# Welcome to the glued wiki!

## Boilerplate

Microservice architecture, basic glued boilerplate app consists of:

- security, performance and monitoring middleware
- json schema based api validation and trivial ui generartion
- database & protocol connectors
- file/object storage controllers
- unified tagging controller
- rbac authorization

Everything else revolves around APIs.

### Auth

- RBAC following relatively closely 
  - https://www.xaprb.com/blog/2006/08/16/how-to-build-role-based-access-control-in-sql/
  - https://www.xaprb.com/blog/2006/08/18/role-based-access-control-in-sql-part-2/

Privileges stacking

- Deny everything
- Allow action X to role (self, user, group, ..) Y1 on object Z
- Deny action  X to role Y2 on object Z if negative privilege (all Y1-Y2={friends except john) can X=read Z=post 123)

Glued's user interface is built by asking the database “what can this user do here?".

- simplicity: RBAC tells the website what the user should see in a **single query**. 
- separation: Information what i.e. an "admin" user can in a script, or what groups have what privileges isn't stored in the code, but in the database. Instead, the **code asks for permission to do what it needs** (i.e. delete a message) and lets the privilege system decide. This is similar to keeping styling out of html and keeping it in css. We don't want any privileges in code, it makes changes to access rights very complicated with growing project size.
- scalability: Complexity and speed should remain virtually constant, independent on database size.


Core features:

- Users are defined individually.
- Users can belong to one or several roles.
- Roles can be granted permissions to take actions.
- Privileges can be defined on individual objects, as well as classes and collections of objects.
- Built-in defaults handle nearly every privilege, and ACL entries are only needed to override or enhance the defaults.
- Actions aren’t static; I can define whatever actions I need. The system contains definitions of actions, as well as defining what types of objects they apply to.

Privileges:

- row level privileges - actions identified by table name + row id (read, update, delete)
- table level privileges - actions identified by table name (read all rows, add a row)
- app privileges - actions outside the mysql (i.e. display menu link/return code on the target url)

## Microservices

### Stor
Tagging CAS file store

### Stacker
Keeps tabs on resources, stuff

### Ohno
Networking, HR, contacts

### Kanban
Project management

