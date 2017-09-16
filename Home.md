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


## Microservices

### Stor
Tagging CAS file store

### Stacker
Keeps tabs on resources, stuff

### Ohno
Networking, HR, contacts

### Kanban
Project management

