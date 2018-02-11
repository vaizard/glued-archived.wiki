# Glued's RBAC Auth

Glued's RBAC Auth model following relatively closely XARPB's design described here:

  - https://www.xaprb.com/blog/2006/08/16/how-to-build-role-based-access-control-in-sql/
  - https://www.xaprb.com/blog/2006/08/18/role-based-access-control-in-sql-part-2/

Glued's user interface is built by asking the database “what can this user do here". Through this principle, we achieve

- simplicity: RBAC tells the website what the user should see in a **single query**. 
- separation: Information what i.e. an "admin" user can in a script, or what groups have what privileges isn't stored in the code, but in the database. Instead, the **code asks for permission to do what it needs** (i.e. delete a message) and lets the privilege system decide. This is similar to keeping styling out of html and keeping it in css. We don't want any privileges in code, it makes changes to access rights very complicated with growing project size.
- scalability: Complexity and speed should remain virtually constant, independent on database size.

The whole RBAC is implemented with tables:

- `t_action` (actions/api verbs definitions)
- `t_authentication` (stores user passwords and other access credentials)
  - :warning: c_uid, c_user_id, c_type, c_username, c_pasword, c_domain, c_limits, c_status)
- `t_implemented_action` (stores what actions are allowed in case of a status of an object)
- `t_privileges` (gives privileges)
- `t_users` (lists users)

and a generic way to construct all Glued's tables (with the exception of `t_action`) with mandatory columns:

```
create table t_foo (
    c_uid             int not null auto_increment primary key,
    c_owner           int not null default 1,
    c_group           int not null default 1,
    c_unixperms       int not null default 500,
    c_status          int not null default 0,
    -- data columns ...
);
```

This denormalizes the RBAC data, having the most frequently fetched ones directly in tables containing application data but ensuring a full featured system by using additional tables.

## Glued RBAC's core features

- Users are defined individually.
- Users can belong to one or several roles, and to one or several groups.
- Roles can be granted permissions to take actions.
- Privileges can be defined on individual objects (rows), as well as classes (code) and collections of objects (tables).
- Built-in defaults handle nearly every privilege, and ACL entries are only needed to override or enhance the defaults.
- Actions aren’t static; We can define whatever actions we need. The system contains definitions of actions, as well as defining what types of objects they apply to.

## Groups and roles

- Most people think of groups and roles as the same thing, but they’re not quite the same in this system. Special types of roles can be defined, which are not directly related to groups. For example, because a user of a website usually needs special privileges to "itself," there’s a special "self" role that grants a user rights to do things to itself that it doesn’t have to any other user. 
- Roles aren’t static, you can define more roles if you want. Actually, anything you can deduce about the relationship between a user and an object is a candidate for a role, should you need it. For example, if your system records who creates each row, you could implement a "creator" role. If your schema tracks who supervises employees, you could have a "supervisor" role.
- Groups are subsets of roles, which is why they are often a convenient way to implement a role. You can implement the "supervisor" role by looking at data to determine if the user is in a supervisory relationship to the object, or you can just add all supervisors to the "supervisor" group. The latter approach is a bit coarser, because it would allow a user to act as a supervisor on a user she doesn’t actually supervise, but you gain simplicity and speed. On the other hand adding everyone to the “self” group would accomplish nothing.
- Groups are static (hard-coded) in this system.
- There is a "root" group which always has permission to do everything.
- There are no primary and secondary groups; all group memberships are equal.

## Actions

- Actions refer to verb {act} in the "can {user} {act} on/to {object}" question.
- Basic UNIX-style actions: _read_ , _write_, and _delete_.
- Since actions are verbs, they are naturally also class methods within Glued. So, i.e., in the _event_ app/datatype, user can (besides the basic three) also _join_ and _withdraw_. [ :warning: replace with better example]
- Actions are stored in the database (table `t_action`), because they are involved in some of the queries. 
- For actions, types matters. Some actions refer to tables, some to table rows, some to code. I.e. the _create_ action will never apply to a row, but always to a table. Actions applicable to an object/row have `t_action.c_apply_object` set to 1.

## Privileges and statuses

We use four types of privileges:

- **object/row privilege** - actions identified by table name + row id (read, update, delete)
  - Every row is owned by both a user and a group (`c_owner`, `c_group` columns)
  - Basic read-write-delete privileges can be granted to the row's owner, to its group-owner, or 'others', just as in UNIX (`c_unixperms` column)
  - Privileges can also be granted on all rows in a given table. Not the row itself, not the table itself, but all rows in the table. (see _global privilege_)
  - Privileges can also be granted to an arbitrary group, which can be a different group than the object’s owner group. (:warning: how?)
- **global privilege** - actions against any row in a table granted by a single privilege.
  - Example usage: officers ought to be able to view details on every user – details which might be hidden from other users.
  - Defined in `t_privilege`
- **table privilege** - actions identified by table name (i.e. create/insert a new object/row). A table level read privilege would be i.e. a "list" privilege, allowing to list all events.
  - Defined in `t_privilege`
- **code privilege** - actions outside the database (i.e. display menu link/return code on the target url)
  - Defined in `t_privilege`

Furthermore, the system recognizes the **status of a row/object**, which allows (i.e. an _event_ object/row) have defined statuses (i.e. "unpublished", "published", "private", "public" and "cancelled") [:warning: better example]. Experience shows, that there is a limited number of statuses applicable to different apps. Therefore, statuses are defined in code as powers of two, packed bitwise [:warning: replace with current status array values]:

```php
$statuses = array(
   "open/closed"     => 1,
   "published/unpublished"    => 2,
   "available/unavailable"      => 4,
);
```
and stored along with each object in `t_foo.c_status` table as the respective number. The answer to the question "which {action} is allowed on which {table} for which {status}" is stored in `t_implemented_action`

```sql
create table t_implemented_action (
    c_id              int(11)         not null,
    c_table           varchar(100)    not null,
    c_action          varchar(100)    not null,
    c_status          int             not null default 0, 
    c_abac            json            default null
    primary key (c_table, c_action)
);
```

⚠️ Do we really need c_id?

Since an object/row might support a given action (such as "_delete_") in several statuses, the statuses are packed in bitwise. If an action is always valid for a given data type, then `c_status` is 0. So, a row with values [ 'event', 'delete', '18' ] would allow to delete events that are 'inactive', or 'canceled'.

The `t_privilege` table's columns mean this:

- `c_role`'s values can be
  - _user_ (privilege is granted to a user, or in the case of an "object/row privilege", the object’s owner)
  - _group_ (privilege is granted to a group, or in the case of an "object/row privilege", the object’s owner_group)
  - _self_
- `c_who` is needed if `c_role` is user or group, and holds the user or group ID to which the privilege is granted.
- `c_action` is the action the privilege grants. This is always required.
- `c_type` specifies whether the privilege is "object", "table", "global", or "code".
- `c_neg` specifies whether the privilege is negative (i.e. for privileges such as "all friends except John")
- `c_related_table` holds the name of the table to which the privilege applies. This is always required, though in the case of a “self” privilege it’s redundant because a “self” privilege always applies to the t_user table.
- `c_related_uid` stores the ID of the object to which the privilege applies, if it’s an object privilege. This has no meaning for table and global privileges, of course. This is also not used for self privileges, because by definition a self privilege has to apply to the user requesting permission to do something.
- `c_protected` is set if the privilege is a sane default that you don't want to mess with. Useful for resetting all privileges to default.


---

Some actions work with several tables (i.e. a commit into two tables with data bound by a join). If this is the case ....... :warning:

### Gotcha's

- Users and ACL entries are objects just like any other, because they’re stored as rows in the database, and thus subject to privileges too.
- Privileges can be contingent on external factors, such as an object’s status.
  - Statuses are defined in :warning:

### Privileges stacking

- Deny everything
- Allow action X to role (self, user, group, ..) Y1 on object Z
- Deny action  X to role Y2 on object Z if negative privilege (all Y1-Y2={friends except john) can X=read Z=post 123)

### Privs overview (do we need this?)

To determine whether a user can take an action you need
    The user’s ID and group memberships.
    The type and identity of the thing in question. Since this article deals only with objects, you need to know the table it lives in, and its c_uid.
    The desired action (read, write, delete).

### Examples

Storing permissions in `t_privileges` is straightforward with _user|group|self_ roles. But how does Glued handle i.e. _supervisor_ role's rights? What's the `t_privileges` entry and where is the user-supervisor assignment?

- A t_privileges entry is defined by `c_role = "supervisor"` and `t_privileges.c_who = NULL`
- In case of a user-role relation (role relates to whole tables, not so much to objects), we usually define this relation with the help of a system group.
- In case of a user-role-object relation, we store the assignment directly in the relevant json object as an embedded `roles` object consisting of named arrays (array name is the role name, array values are user-ids), for example

```json
"roles": {
	"creator": [23],
	"participant": [23, 434, 333, 223, 11],
	"supervisor": [40, 12],
	"some-other-role": [1]
}
```

Let's try a different example. If we were to reimplement Facebook on top of Glued, we'd have in the simplest case t_profiles and t_posts tables. The t_profiles' json column would store all "about me" information, as well as relationships to other users (i.e. information about who is my friend), as always in the roles object: `"roles": { "friend": [1,33,44,53] }`. Assuming users can post on our wall publicly, or only so that their friends see the post, when serving from the t_posts, a lookup needs to be done to the t_profiles.c_json.roles.friends array.

⚠️ There should be a hardcoded array linking ["role","table-with-json"] pairs. The table-with-json is the place where to request role data (i.e. in t_profiles for t_posts data). In cases when role is the same for different tables (i.e. creator role for t_events and t_issue), ["role","_SELF_"] was suggested, but is problably still problematic for cases when we need to know which creator is meant.
⚠️ There should be a hardcoded array with tables that permissions are applied to. For form generation?

---

Helper tables:

Glued uses `t_implemented_roles` to store which roles to show in RBAC forms in relation to which tables (valid tables are stored in a json object). This makes the user interface less cluttered (irrelevant roles are not offered at all).

```
CREATE TABLE `t_implemented_roles` (
  `c_uid` int(11) NOT NULL,
  `c_role` varchar(50) NOT NULL,
  `c_tables` json DEFAULT NULL,
  `c_description` text
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

---

Statuses are properties of an object. Applying status privileges prevents senseless actions. I.e., the root user has always the privilege to unpublish an event. But an already unpublished event can't be unpublished more. Status-related privileges are preconfigured by developers, any change to them will usually result in explosions and tragedy.

---

Permissions inheritance. Glued's RBAC implementation doesn't use inheritance to prevent complexity. The exception to this rule is the _Stor_ component, which is Glued's CAS storage common to all other components. Stor uses two tables `t_stor_links` and `t_stor_objects`, with respect to permissions, only `t_stor_links` is relevant:

```sql
CREATE TABLE `t_stor_links` (
  `c_uid` int(10) UNSIGNED NOT NULL,
  `c_owner` int(10) UNSIGNED NOT NULL DEFAULT '1',
  `c_unixperms` int(10) UNSIGNED NOT NULL DEFAULT '500',
  `c_status` int(10) UNSIGNED NOT NULL DEFAULT '0',
  `c_sha512` char(128) NOT NULL,
  `c_path` varchar(100) NOT NULL,
  `c_filename` varchar(255) NOT NULL,
  `c_inherit_table` varchar(50) DEFAULT NULL,
  `c_inherit_object` int(11) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;
```

Since each file is inherently bound to a component (`c_inherit_table`) and an object (`c_inherit_object`), permissions to files are inherited from them. The same users who get to read a specific object (i.e. the event "My Birthday Party"), get to read files associated with this object.

- :warning: explain owner, unixperms, status
- :warning: describe user/team/team-of-teams files
- :warning: remove c_path and use only c_inherit_table?
- :warning: describe exceptions from inheritance (neg. permissions)

- Listing and reading files is allowed to anyone with read access on the object which's permissions are inherited.
- Renaming, updating and copying files is allowed to anyone with write access on the object which's permissions are inherited.
- Deleting files is allowed to anyone with write access on the object which's permissions are inherited.



---

negative roles only for users, not groups or roles

---

**What does `t_implemented_action.c_abac` do?** This json column is meant to store [ABAC rules](https://en.wikipedia.org/wiki/Attribute-based_access_control), allowing the RBAC system to act upon external conditions. I.e. if glued will have to implement rules such as "read permission applies only to US IP addresses between 10 p.m. and 6 p.m., otherwiser read is forbidden", those rules will be stored in the c_abac.

---

⚠️ jak to dopadlo?

- pokud nemam zakazano, mohu mit povoleno. pokud jsem mezi uzivateli nebo aspon v jedne ze skupin, ktere mohou, mam to. pokud jde o self roli, mam to. pokud jde o spesl role jako creator, friend, friend of friends, neobjede se to bez dalsiho cteni.
   - zde jsou 4 moznosti jak toto implementovat.
     a) vsechno mit v megajoinu. to povazuju za extrem.
     b) napsat funkci, ktera generuje sql dotaz (ktera ten megajoin napise za tebe). protoze jsem vznesl pozadavek na standardizaci zapisu roli do json stringu tak, aby byly vzdy v { "data": { ... , ... , "roles": { "creator": [2], "friend": [33,3331,12]  }}}, lze toto nejak rozumne automatizovat.
    c) napises stored procedure, ktera bude vracet zda jsi v dane roli binarni hodnotu .. to je alternativa bodu b
    d) vratis seznam roli ktere mohou a pak udelas queries jestli jsi v nich separatne, coz je vlastne to same co b) jen vic lame.

---

Root middleware is a quick workaround architected against the sense and logic of the whole RBAC authorization. Its a temporary piece of code logic granting privileges to root outside the RBAC system and will be removed soon.

---

What is the difference between `read global` and `read table` privileges, if any? The difference can be defined somewhat arbitrarily (implementation dependent), so we eventually decided to stick to the definition that XARPB used to avoid confusion. So as of current, the difference is logic based on the following example given by XARPB:

- global "read" applies to all rows in a given table.
- table "read" we didn't define yet, but a table "list" is, equivalent to the executable bit on a directory in UNIX.

We don't really buy the executable bit as a good comparison, so we'll just avoid table read permission unless we have a good idea how to use it. We'll be using the list, write, delete tables privileges for sure.  Preventing listing hidden/private items will be done with the use of either negative privileges or a "don't list to everyone" status flag.
