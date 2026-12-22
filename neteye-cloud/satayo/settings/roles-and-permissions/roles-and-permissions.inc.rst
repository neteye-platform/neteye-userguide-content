.. _satayo-roles-and-permissions:

Roles and Permissions
~~~~~~~~~~~~~~~~~~~~~

A **role** determines what users can see and change in a
:ref:`SATAYO space <satayo-spaces>`.
When you assign a role to a Keycloak group, all its members get the
permissions of that role.

In the |sat| header, select :menuselection:`Settings / Roles and permissions`.
You must be a space administrator to manage roles in the current space.
Tenant administrators can manage roles in every space.

Each row shows the role's groups, description and global permission level.
If a role has more than three groups, hover over the list to see them all.
A green tick in the **Admin** column identifies a space administrator role.
Select a row to see the permissions for individual organizations and
monitored domains.

None of the roles on this page lets you create or delete findings.

Create a Role
=============

#. Select :guilabel:`Create role`. Under **Role name**, enter a name of up
   to 64 characters. You can also add a description. Role names must be
   unique in the space, regardless of capitalization. The prefix
   ``__internal__-`` is reserved.
#. Under **Groups**, select at least one group. For details, see
   :ref:`satayo-role-groups`.
#. Choose whether group members need space administrator access.

   * Turn on :guilabel:`Is space admin?` to grant administrator access.
     Members can manage roles and have global **Edit** access. The switch
     disables individual permissions for organizations and domains.
     Select :guilabel:`Create role` to finish.
   * Leave the switch off to set permissions in the following steps.

#. Under **Global permission level**, choose :guilabel:`No global access`,
   :guilabel:`View all organizations and domains` or
   :guilabel:`Edit all organizations and domains`.
#. To set a different level for one organization, select
   :guilabel:`Add organization` and choose the organization. Select
   :guilabel:`View all domains` or :guilabel:`Edit all domains`. If you
   choose :guilabel:`Only the selected domains`, add at least one domain.
   The other domains will retain the global level.
#. For an individual domain, select :guilabel:`Add domain` under its
   organization. Choose the domain and select :guilabel:`View` or
   :guilabel:`Edit`.
#. Select :guilabel:`Create role`.

If a user has several roles, check :ref:`how permissions combine
<satayo-how-permissions-combine>` to see which data they can view or edit.

.. _satayo-role-groups:

Assign a Role to Groups
-----------------------

Under **Groups**, search for a group and select it. Repeat for each group
you want to add. Each role must be assigned to at least one group and can
be assigned to up to 50 groups. To remove a group, select the trash icon
next to its path.

Subgroups do not inherit the roles of their parent group. For example, to
give the same role to ``/analysts`` and ``/analysts/night``, add both paths.

If a group is missing from the list, or if |sat| cannot load the list,
type the path in **Groups**. For example, type ``analysts/night`` and select
:guilabel:`Add group "/analysts/night"`. |sat| adds the leading slash.
The path must match the group in Keycloak exactly, including capitalization.
|sat| saves the path even if the group does not exist yet. It does not
create the group in Keycloak.

Edit or Delete a Role
=====================

Select :guilabel:`Edit` in the row of the role you want to change.
:ref:`Add or remove groups <satayo-role-groups>` or change the permissions,
then select :guilabel:`Save`. For a
:ref:`protected role <satayo-protected-roles>`, compare **Current groups**
with **New groups** and select :guilabel:`Change groups` to confirm.

To delete the role, select :guilabel:`Delete role` and confirm with
:guilabel:`Delete`. Members keep the permissions they get from other roles.

.. warning::

   If you remove the only group that gives you administrator access, |sat|
   returns you to the Dashboard. A tenant administrator can restore your
   access.

.. note::

   Users who were able to edit roles before the upgrade to permission
   levels now have space administrator access, including global **Edit**.
   To restrict a role, turn off :guilabel:`Is space admin?` and review its
   permissions before you save.

.. _satayo-protected-roles:

Protected Roles
===============

Each space has three roles with the :guilabel:`Protected` label. You can
change their groups, but you cannot change their permissions or delete them.

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Role
     - Permissions in the current space
   * - **Viewer**
     - View all organizations, monitored domains and findings.
   * - **Editor**
     - View and edit all organizations, monitored domains and findings.
   * - **Admin**
     - All **Editor** permissions, plus access to role management and
       :ref:`experimental features <satayo-experimental-features>`.

.. _satayo-how-permissions-combine:

How Permissions Combine
=======================

Within a role, |sat| uses the most specific permission. For example, choose
**View** for the whole space, **Edit** for one organization and **View**
for ``example.com`` in that organization. Members can edit all the other
domains of that organization, but they have read-only access to
``example.com``.

If a user has several roles, |sat| uses the highest permission for each
organization and domain. Continuing this example, a user can still edit
``example.com`` if another role grants **Edit** for that domain.

.. tip::

   To give a group read-only access to ``example.com`` alone, start with
   :guilabel:`No global access`. Add its organization, choose :guilabel:`Only
   the selected domains`, then add ``example.com`` with :guilabel:`View`.
   Check whether other roles give the users additional access.
