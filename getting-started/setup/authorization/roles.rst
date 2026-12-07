.. _auth-roles:

Roles
~~~~~

`Roles
<https://icinga.com/docs/icinga-web/latest/doc/06-Security/#roles>`__
(:menuselection:`Configuration > Access Control > Roles`) are named sets of
`permissions
<https://icinga.com/docs/icinga-web/latest/doc/06-Security/#permissions>`__
and `restrictions
<https://icinga.com/docs/icinga-web/latest/doc/06-Security/#restrictions>`__
that make it easier to allow many similar users to carry out common
tasks, or to assign permissions in sets if multiple users have
overlapping needs for different modules. If you have multiple users or
groups of users needing similar sets of permissions, assigning a
single role is much faster than assigning a large number of
permissions to multiple users one at a time.

In general, permissions allow users to perform a certain set of actions.
They are separated into hierarchical namespaces corresponding to the
names of modules, where the ``*`` (wildcard) character can be used to
designate all permissions within a given namespace. Restrictions, instead,
are used to limit information that can be viewed in forms, dashboards,
reports, etc., and support the same filtering expressions used in
Icinga DB.

Some examples of roles include:

* A *root* role, which grants all permissions at once because the
  *Administrative Access* setting is enabled
* Roles that assign permissions to users per module, such as:

  * Accessing the Analytics module
  * Configuring elements in Director
  * Showing all business processes (see the example in
    :numref:`figure-create-role`)

* Roles that allow operators to only do specific tasks, like:

  * Configuring notifications (*director/notifications*)
  * Processing commands for toggling active checks on host and
    service objects (*icingadb/command/feature/object/active-checks*)
  * Adding comments but not necessarily deleting them
    (*icingadb/command/comment/add*)

As the Icinga Web 2 documentation explains, by default
`all actions are prohibited <https://icinga.com/docs/icinga-web/latest/doc/06-Security/>`__.
When a user holds more than one role, the roles are combined
to grant *more* access, never less:

* **Permissions** from all roles are added together
* A **Refusal** in any role overrides the same permission in every other role
* **Restrictions** from different roles are combined with ``OR``
* If any role has *Unrestricted Access*, all restrictions are ignored

Role inheritance (the :guilabel:`Inherit From` field) does not merge a parent and
a child into a single more restrictive role, which would be the intuitive
behavior for most people. The user receives both roles. For example, suppose a
parent role restricts visibility to Tenant A, and a child role inherits it and
restricts visibility to one host group in Tenant A. The intended result is::

   Tenant A AND host group

But Icinga DB and Business Process instead combine the filters as::

   Tenant A OR host group

which unintentionally allows the user to see all of Tenant A.

.. warning:: A child restriction without the tenant condition can expose
   **other tenants'** data: ``Tenant A OR host.name=web*`` matches the
   ``web*`` hosts of every tenant. Include the tenant condition in every
   restriction, and check the effective access in each module, because
   modules can apply their own rules.

For further details, see `Inheritance
<https://icinga.com/docs/icinga-web/latest/doc/06-Security/#inheritance>`__
in the Icinga Web 2 documentation.

To create a new role, click on the action :guilabel:`Create a New Role` as
shown in :numref:`figure-list-roles`. You can also edit an existing role by
clicking on its name in the table, and remove a role by clicking the ✖ icon at
the right of its row.

.. _figure-list-roles:

.. figure:: /getting-started/setup/img/authentication-roles-default-01.png
   :alt: list of existing roles

   The list of existing roles.

Permissions can be granted on a per-module basis using the form at the
bottom of the :guilabel:`New Role` panel, as shown in the figure below.
The permissions of Icinga Web 2 and Icinga DB are listed in the
`Icinga Web 2
<https://icinga.com/docs/icinga-web/latest/doc/06-Security/#general-permissions>`__
and `Icinga DB Web
<https://icinga.com/docs/icinga-db-web/latest/doc/04-Security/#permissions>`__
documentation; other modules describe their permissions in their own
documentation. For restrictions, you must enter the appropriate
`filtering expression
<https://icinga.com/docs/icinga-db-web/latest/doc/04-Security/#filters>`__.
These expressions can reference defined variables, such as user and
group names, and use regular expressions.

.. Note:: Whenever you change permissions or restrictions for any
   module, you will need to log out of |ne| and then log back in
   before the new settings take effect.

.. _figure-create-role:

.. figure:: /getting-started/setup/img/authentication-roles-create-01.png
   :alt: create new role

   Adding a new role with permissions and restrictions.

|ne| automatically enables the `Full group path` feature in **Keycloak**. This
means that the full path of a group is used as the group name in |neb|. For
example, if you have a group named ``admins`` inside a group named ``icinga``,
the full group path will be ``/icinga/admins``. If the group is at the root
level, the full group path is simply ``/groupname``. This is useful for avoiding
name collisions when you have groups with the same name in different parent
groups from imported federations or IdPs. The following image illustrates the
full group path as shown in the Keycloak Web UI, under the ``User details``
section > ``Groups``.

.. _figure-full-group-path:

.. figure:: /getting-started/setup/img/authorization-group-full-path.png
   :alt: keycloak full group path

   Full group path shown in the Keycloak Web UI.
