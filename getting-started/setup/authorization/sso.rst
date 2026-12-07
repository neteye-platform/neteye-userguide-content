.. _neteye-sso:

Module Permissions and Single Sign-On Within |ne|
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

|ne|'s modular architecture lets you integrate third-party modules to
extend its functionality. However, accessing some modules in |ne|
may require a dedicated user account specific to that module. This situation
therefore implies that to carry out some activities within |ne|,
different users are required: one for |ne| itself, and one for the module.

In order to ease access to all third-party modules installed on |ne|
4, the `Single Sign-On <https://en.wikipedia.org/wiki/Single_sign-on>`__
(**SSO**) functionality has been implemented for a few modules and will
soon be extended to others. This section describes how module permissions
work in |ne| and then presents the logic behind SSO.


Users, Roles, and Module Permissions
````````````````````````````````````

This section outlines the main properties and interaction of users, roles, and
permissions for modules.

#. A **User** is an account that allows someone to log in to |ne|, and to have
   different *Roles*.

#. A **Role** is a set of permissions for one or more modules.

#. A **Permission** for a module is a rule that defines the level of
   access to a module. Modules usually offer different levels of access.
   However, two permissions are common to every module:

   -  **Full Module Access** grants administrative access to the module.
      In other words, all of the module's functionality is available.
   -  **General Module Access** only shows the module in the menu, but is a
      requirement to assign other permissions (if it has any).

   :numref:`figure-create-role` shows what the permissions page looks like.

#. A **Restriction** lets you specify one or more subsets of either
   *allowed actions* or *accessible entities* for the role.

   In addition to the two permissions *Full Module Access* and *General Module
   Access*, each module can have extra *permissions* and *restrictions*. The
   documentation for each module defines and explains how to use them.

#. A **Refusal** denies a permission. It :ref:`overrides <auth-roles>` the same
   permission granted by any other role of the user.

.. note:: If a user has more than one role, including roles received
   through inheritance, the roles are combined to grant *more* access:
   permissions are added together and restrictions are combined with ``OR``.
   Modules can apply their own rules on top of this, so check the
   effective access in each module. See the section on :ref:`auth-roles`.


Single Sign-On Architecture
```````````````````````````

.. Should this mention Keycloak?
   AI suggests:
   * Add one sentence linking to the existing Keycloak login-flow diagram at
     :numref:`figure-keycloak-flow-architecture`
   * Add a sentence in between the two paragraphs saying that how later role
     changes reach the module profile depends on the module. For example,
     GLPI synchronizes the profile at each login (:ref:`glpi-permissions`)

The SSO mechanism implemented in |ne| allows you to log in to |ne|
with a single user account (for example, **john-acme**) and then access all
modules configured for SSO, provided the role associated with *john-acme* has
the corresponding permissions on those modules.

.. Should this mention which modules use SSO?  AI suggests yes: GLPI
   (:ref:`glpi-permissions`), ITOA (:ref:`itoa-user-permissions-conf`) and
   ntopng (:ref:`monitor-network-advanced`)

If *john-acme* has a role granting him permission to access an SSO-enabled
module, then the first time he tries to access that module from |ne| a new
profile for *john-acme* will be created automatically with the defined
*permissions* and *restrictions* in the module.
