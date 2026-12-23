.. _satayo-settings:

Settings Overview
~~~~~~~~~~~~~~~~~

Select the :guilabel:`Settings` gear icon in the |sat| header to see the
pages you can access. If you do not see the icon, you do not have access to
Settings. A direct link to Settings then takes you to the Dashboard.

.. _page-layout:
.. _settings-pages:

Settings Options
================

.. list-table::
   :header-rows: 1
   :widths: 25 50 25

   * - Page
     - What you can do
     - Required access
   * - :ref:`Global settings <satayo-global-settings>`
     - Review the intelligence requirements for the current
       :ref:`space <satayo-spaces>`, such as monitored assets and priority
       users.
     - Global **View** or **Edit**
   * - :ref:`Keywords <satayo-keywords-settings>`
     - See which keywords each monitoring service uses in the current space.
     - Global **View** or **Edit**
   * - :ref:`Roles and permissions <satayo-roles-and-permissions>`
     - Assign groups to roles and control access to organizations, monitored
       domains and findings in the current space.
     - Space administrator
   * - :ref:`Experimental features <satayo-experimental-features>`
     - Turn optional features on or off for your own account.
     - Space administrator
   * - :guilabel:`Tenant settings`
     - Review the intelligence requirements that spaces can inherit from
       the tenant.
     - Tenant administrator

On **Global settings** and **Keywords**, the label beside the page title
tells you whether the values are **Space settings** or **Inherited from
tenant**.

.. note::

   The internet facing mappings are no longer part of Settings. To record
   which internal hosts sit behind your public IP addresses, use
   :ref:`Exposure mapping <satayo-exposure-mapping>` in the **Tools** menu.
   Links to the former **Internet facing mappings** settings page open the
   tool.

Read-Only Settings Tables
=========================

**Global settings**, **Keywords** and **Tenant settings** show one row per
setting. If a value is missing or needs an update, contact the Cyber Threat
Intelligence team through |support|_. Use the following columns to review
the configured values:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Column
     - Content
   * - Requirement / Service
     - The name of the setting, with a short description of its purpose.
   * - Status
     - Whether the setting is configured. A green tick means that the
       setting is configured, a warning icon means that it is only partially
       configured, and a red cross means that no data is available.
   * - Details
     - A summary of the configured values, such as counters and a preview of
       the first values. When there are more values than the preview shows,
       the number of the remaining ones is displayed as **(+N more)**.
   * - Action
     - :guilabel:`View All` lists every configured value. :guilabel:`View`
       opens the related findings.

If the settings fail to load, select :guilabel:`Retry`.
