.. _neteye-sso:

Module Permissions and Single Sign-On Within |ne|
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

|ne| modular architecture lets you integrate third-party modules to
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

1. A **User** is an account that allows to login to |ne| and can have
   different *Roles*.

2. A **Role** is a set of permissions for one or multiple modules.

3. A **Permission** for a module is a rule that defines the level of
   access to a module. Modules usually offer different levels of access.
   However, two permissions are common to every module:

   -  **Full Module Access** grants administrative access to the module.
      In other words, the entire module's functionality is available.
   -  **General Module Access** only shows the module in the menu, but is a
      requirement to assign other permissions, if available for that module.

4. A **Restriction** lets you specify one or more subsets of either
   *allowed actions*, or *accessible entities* for the role.

   In addition to the two permissions *Full Module Access* and *General Module
   Access*, each module can have extra *permissions* and *restrictions*. The
   documentation for each module defines and explains how to use them.

.. note:: If a user has more than one role, including roles received
   through inheritance, the roles are combined to grant *more* access:
   permissions are added together and restrictions are combined with ``OR``.
   Modules can apply their own rules on top of this, so check the
   effective access in each module. See the section on :ref:`auth-roles`.


Single Sign-On Architecture
```````````````````````````

The SSO mechanism implemented in |ne| allows you to log in to |ne|
with a single user account, let's call it **john-acme**, and then access all
modules configured for SSO, provided the role associated with *john-acme* has
the corresponding permissions on those modules.

If *john-acme* has a role granting it permission to access an SSO-enabled
module, then the first time he tries to access that module from |ne| a new
profile for *john-acme* will be created automatically with the defined
*permissions* and *restrictions* in the module.
