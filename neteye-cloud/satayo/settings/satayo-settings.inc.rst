.. _satayo-settings:

Settings
~~~~~~~~

To open **Settings**, select the gear icon in the |sat| header and choose a
page. The menu and the Settings side navigation list only the pages you can
access. If you cannot access any of them, the gear icon does not appear and
a direct link to Settings takes you to the Dashboard.

.. _page-layout:
.. _settings-pages:

Settings Options
================

* :ref:`Global settings <satayo-global-settings>`: Review the intelligence
  requirements for the current space, such as monitored assets and priority
  users. The page is read-only.
* :ref:`Keywords <satayo-keywords-settings>`: See which keywords each
  monitoring service uses in the current space. The page is read-only.
* :ref:`Experimental features <satayo-experimental-features>`: Turn optional
  features on or off for your own account without affecting other users.
* **Tenant settings**: Review the intelligence requirements that spaces can
  inherit from the tenant. This page is read-only.

The first three options require permission to edit roles in the current
space. **Tenant settings** requires permission to manage settings for the
whole tenant. On **Global settings** and **Keywords**, the label beside the
page title tells you whether the values are **Space settings** or
**Inherited from tenant**.

Data Enrichment
---------------

Under :ref:`Data enrichment <satayo-data-enrichment>`, choose
:ref:`Internet facing mappings <satayo-internet-facing-mappings>` to record
how a public endpoint maps to internal hosts. You can manage mappings if you
can edit roles or have the global permission to edit all organizations in the
current space. Each entry has three parts:

* **External**: The public IP address or domain and the ports it accepts.
* **IP Whitelisting**: The source IP addresses or networks allowed to connect.
  Leave the switch off if any source can connect.
* **Internal**: The destination IP addresses and ports behind the public endpoint.

Read-Only Settings Tables
=========================

**Global settings**, **Keywords** and **Tenant settings** show one row per
setting. If a value is missing or needs an update, contact the Cyber Threat
Intelligence team. Use the following columns to review the configured values:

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
     - When available, **View All** opens a window listing every
       configured value, while **View** opens the related findings.

If the settings cannot be loaded, an error message is shown together with a
**Retry** button.
