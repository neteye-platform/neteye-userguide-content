.. _satayo-exposure-mapping:

Exposure Mapping
~~~~~~~~~~~~~~~~

Use **Exposure mapping** to record which internal hosts and ports receive the
traffic sent to the public IPv4 addresses of your organizations (port
forwarding, or :abbr:`DNAT (Destination Network Address Translation)`), and
which sources may reach them. The tool also shows your *coverage*: which
addresses and open ports still lack a mapping.

|sat| uses the mappings in two places:

* on the :ref:`matching findings <satayo-mappings-on-findings>`, which show the
  internal destinations and the allowed sources;
* in :ref:`Vulnerability exposure <satayo-vulnerability-exposure>`, to tell
  which internal IP addresses can be reached from the internet.

Recording a mapping does **not** change your firewall rules.

.. note::

   Exposure mapping replaces the former **Internet facing mappings** page in
   **Settings / Data enrichment**, and links to that page open the tool. The
   existing mappings of public IPv4 addresses were moved to the tool, once
   for each organization in which the address is a finding, and without an
   application or a note. Mappings of domains and of IPv6 addresses were not
   moved.

Open the Tool
=============

Open the **Tools** menu in the header of the |sat| web interface and select
**Exposure mapping**. The tool is available if you may view at least one
active organization of the current space. Permissions that apply only to
monitored domains do not give access to the tool.

You can change the mappings of an organization only if your
:ref:`role <satayo-roles-and-permissions>` lets you edit that organization.
Space and tenant administrators may edit all organizations. On
an organization that you may only view, the panel of an IP address shows
**View only: you may not change the mappings of this organization.**, and its
mappings are read-only.

The tool always shows the current data: mappings have no history, and the
:ref:`time machine <satayo-time-machine>` is not available on this page.

The Inventory
=============

The tool lists every IPv4 address that has an open
:ref:`IPv4 Address <ipv4_address_item>` finding in your organizations. The same
address in two organizations appears twice, each time with its own mappings.
For each address, the inventory shows:

* the **ports** that are open, taken from the open :ref:`Port <port_item>`
  findings of the address. An address without open ports shows
  **All ports**;
* the **DNS** names whose A record points to the address, taken from the open
  :ref:`DNS Entry <dns_entry_item>` findings;
* the recorded mappings, and the resulting status.

The :ref:`organization selector <satayo-organization-selector>` of the header
limits the inventory, the coverage, the counters and the exports to the
selected organization.

.. _satayo-exposure-mapping-statuses:

Statuses
--------

A mapping documents a port only if at least one of its destinations is an
internal IP address. A mapping with only a hostname, or only an application,
leaves the port **Incomplete**.

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Status
     - Meaning
   * - **Mapped**
     - Every open port of the address that is not marked as not applicable has
       a mapping with an internal IP address. An address without open ports is
       mapped when it has such a mapping.
   * - **Incomplete**
     - The address has at least one mapping, but it is not yet mapped: for
       example, a port has a mapping without an internal IP address, or only
       some of the open ports have a mapping.
   * - **Unmapped**
     - The address has no mapping.
   * - **Not applicable**
     - A user marked the address as
       :ref:`not applicable <satayo-exposure-mapping-not-applicable>`, or
       marked all its open ports. It counts as covered.

Two more tags can appear on a mapping:

* **Obsolete**: the mapping covers a port range in which no port is open
  anymore. It usually points to a mapping that needs an update or can be
  deleted. An obsolete mapping still counts as a mapping: an address whose
  only mapping is obsolete is **Incomplete**, not **Unmapped**.
* **Ports unknown**: the external ports of the mapping were not recorded, for
  example because an import row had no external port. Such a mapping covers
  no open port until you
  :ref:`fill in its ports <satayo-exposure-mapping-edit>`.

.. note::

   **Mapped** means that the routing is documented, not that the internal host
   is exposed. :ref:`Vulnerability exposure <satayo-vulnerability-exposure>`
   considers an internal host exposed only through a mapping of an address
   whose IPv4 Address finding is marked as external, and only when the
   mapping covers all ports or a port that is open. A mapping with unknown
   ports never makes a host exposed, even when it makes an address without
   open ports **Mapped**.

Page Layout
===========

From top to bottom, the page shows the following elements:

Coverage
   The share of addresses that are **Mapped** or **Not applicable**, and the
   number of covered addresses out of all addresses, for example
   **45 of 60 IPs**. A bar and its legend split the addresses into
   **Mapped**, **Not applicable** and **Needs attention** (Incomplete or
   Unmapped). Select a part of the bar or of the legend to open the matching
   tab. Select :guilabel:`How coverage works` (the **i** icon) to see the
   definitions of the statuses.

Organization table
   When more than one organization has IP addresses, a table shows for each
   organization the number of addresses, a bar with their statuses, the number
   of addresses in each status, the number of addresses with obsolete
   mappings, and the coverage.

   * Select an organization to show only its addresses. This is the same as
     selecting it in the organization selector of the header. Select it again
     to show all organizations.
   * Select a segment of a bar to select the organization and open the tab of
     that status at the same time.
   * Select the arrow on the right of the coverage to hide or show the table.
   * Drag the divider below the table to resize it, or double-click the
     divider to restore the default height. |sat| remembers the height in your
     browser.

Tabs and filters
   * The tabs **Unmapped**, **All**, **Mapped** and **Not applicable** filter
     the table by status, and show the number of addresses in each. The page
     opens on **Unmapped**, which also contains the **Incomplete** addresses,
     so that it lists all the work that remains.
   * The search finds addresses by IP address, organization, DNS name, open
     port, and by the application, note, ports, internal destinations and
     allowed sources of their mappings.
   * Turn on **Obsolete mappings** to show only the addresses that have at
     least one obsolete mapping.

Table
   The columns are **External IP**, **DNS**, **Organization** (only when the
   page shows more than one organization), **Ports**, **Internal destination**
   (the first application and internal host of the mappings), **Ports mapped**
   (for example **2/3**, or **n/a** for an address that is not applicable)
   and **IP status**. A warning icon next to **Ports mapped** marks an address
   with obsolete mappings. You can sort the table by any column, and choose to
   show 10, 25, 50 or 100 rows per page.

.. figure:: exposure-mapping/img/unmapped-tab.png

   The **Unmapped** tab, with the coverage and the table of organizations

The Panel of an IP Address
==========================

Select an IP address in the table to open its panel on the right side of the
page. The header of the panel shows the organization, the address with its
status, its **Domains**, how many of its open ports are mapped and, for an
address marked as not applicable, the reason.

The list below the header contains:

* one item for each open port, with its status and its applications and
  internal hosts, or **No details yet**;
* an **All ports** item, for an address without open ports;
* one item for each mapping that no open port reaches, with the **Obsolete**
  or **Ports unknown** tag;
* one item for each **Closed port** that is still marked as not applicable.

Select an item to see its mapping. Select :guilabel:`Back to the ports` to
return to the list.

.. figure:: exposure-mapping/img/ip-panel.png

   The panel of an IP address whose four open ports are mapped

.. _satayo-exposure-mapping-edit:

Map a Port
----------

If you may edit the organization, selecting an item opens the mapping form.
To document a port:

#. Select the port in the panel of the IP address. For an address without
   open ports, select **All ports**.
#. Optionally, under **Application**, enter the name of the application that
   receives the traffic, for example ``Customer portal``.
#. Under **Destination 1**, enter the **Internal IP or hostname** that
   receives the traffic, as an IPv4 address, an IPv6 address or a hostname.
   Enter an IP address whenever you know it: only a destination with an IP
   address makes the port **Mapped**.
#. Under **Internal port**, keep :guilabel:`Same as external` if the internal
   port is the same as the public one. Otherwise, choose
   :guilabel:`Different port` and enter the internal port under **Port**.
#. Select :guilabel:`Add row` for each additional destination behind the same
   port, for example the nodes of a load-balanced service.
#. Optionally, enter a **Note** with more context.
#. If only certain sources may reach the port, expand **IP whitelisting**,
   set **Source access** to **Restricted** and enter the
   **Allowed IPs or networks**, such as ``192.0.2.201`` or the network
   ``198.51.100.0/24`` in :term:`CIDR` notation. Keep **Unrestricted** if any
   source may connect.
#. Select :guilabel:`Save`.

For example, if public port ``443`` of ``203.0.113.10`` forwards to port
``8443`` on ``10.0.0.5``, select port ``443``, enter ``10.0.0.5`` as the
internal IP, choose :guilabel:`Different port` and enter ``8443``.

.. figure:: exposure-mapping/img/port-mapping-form.png

   The form of port 443, whose mapping of all ports also covers ports 22, 80
   and 110

The following rules apply:

* A port of an address belongs to at most one mapping. A mapping of
  **All ports** excludes all other mappings of the address, except the ones
  with unknown ports.
* The read-only **External port** field shows the public ports of the
  mapping: the selected port for a new mapping, **All ports**, or the ports of
  an existing mapping.
* A mapping can cover several ports, for example when it was imported. When
  you edit it from one of its ports, the form shows **This mapping also
  covers** followed by the other ports: your changes apply to all of them.
  In the same way, :guilabel:`Delete mapping` removes the mapping from all its
  ports.
* For a mapping with unknown ports, the form shows the editable
  **External ports** field instead. Enter its ports or ranges, such as
  ``443, 8000-8100``, to turn it into a regular mapping.
* A mapping has at most 256 destinations, 256 allowed sources and 64 port
  ranges. The application has at most 200 characters, and the note at most
  2,000 characters. There is no limit on the number of mappings.
* You cannot map an address or a port that is marked as not applicable:
  reopen it first.

If someone else changes or deletes the mapping while you are editing it, |sat|
does not overwrite their changes: the form shows **This mapping changed**.
Select :guilabel:`Reload` to see the current mapping. This discards your
unsaved edits.

On an organization that you may only view, selecting an item shows the
mapping read-only, or **No mapping is documented for this item.**

.. _satayo-exposure-mapping-not-applicable:

Mark as Not Applicable
----------------------

Mark an address or a port as not applicable when it does not need a mapping,
for example because it does not forward traffic to an internal host. A marked
address or port counts as covered.

* To mark an address, select :guilabel:`Mark IP not applicable` in the header
  of its panel. In the **Mark as not applicable** dialog, enter the
  **Reason (required)** and select :guilabel:`Save`. Marking an address
  removes the marks of its ports. Its mappings are kept: you can still delete
  them, but you cannot change them or add new ones until you reopen the
  address.
* To mark a port, select it and then :guilabel:`Mark port not applicable`.
  This is possible only for a port without a mapping: delete the mapping
  first.
* To change the reason, select :guilabel:`Edit reason` next to it. The reason
  has at most 2,000 characters.
* To remove a mark, select :guilabel:`Reopen IP` or :guilabel:`Reopen port`.

The mark of a port stays when the port is no longer open: the panel shows it
as **Closed port** with its reason. Such a mark does not count toward the
coverage, but it still prevents mappings that cover the port. Select
:guilabel:`Remove mark for port` to remove it.

Import and Export
=================

The :guilabel:`Export` menu downloads the inventory as a CSV file. The export
contains all the addresses of the selected organization, or of all
organizations, regardless of the tab, the search and the **Obsolete mappings**
filter.

* :guilabel:`Export all` downloads the whole inventory, with one row for each
  open port and internal host, the statuses, the allowed sources and the
  reasons of the marks. The **Row type** column tells the stored mappings
  (**Mapping**) from the open ports and addresses without a mapping
  (**Inventory**).
* :guilabel:`Export missing mappings` downloads only the ports and addresses
  that are **Unmapped** or **Incomplete**, with the columns that the import
  reads. Fill in the file and import it to complete your mappings.

If you may edit at least one organization, select :guilabel:`Import mappings`
to add mappings from a CSV, TSV or XLSX file of up to 2 MB and 2,000 rows.
Select :guilabel:`Download template` to get an example file.

* The first row names the columns: **Organization**, **External IP**,
  **External port**, **Internal IP or hostname**, **Internal port**,
  **Application**, **Notes** and, optionally, **Allowed sources**. For an
  XLSX file, only the first sheet is read.
* Every row needs the **Organization**, written as its name, the
  **External IP**, and an **Internal IP or hostname** or an **Application**.
* Leave **External port** empty if the ports are unknown, or enter
  ``All ports``, or a list of ports and ranges, such as ``443; 8000-8100``.
  Leave **Internal port** empty if it is the same as the external port.
* Rows with the same organization, address and ports become one mapping, with
  one destination for each row. Such rows must not have different
  applications, notes or allowed sources; leave the repeated values empty if
  you prefer. Rows with unknown ports are also grouped by application.
* Rows whose ports are all covered by an existing mapping, for example a
  mapping of **All ports**, are merged into it: they add their missing
  destinations to the whole mapping and fill its empty fields, but do not
  replace any value.
* In a file created with :guilabel:`Export all`, the status columns and the
  **Inventory** rows that you did not fill in are ignored.

The import is all or nothing. If a row has an error, nothing is imported and
|sat| lists the rows to fix. Examples of errors are an address that is not an
open IPv4 Address finding of the organization, an organization that you may
not edit, ports that only partly overlap an existing mapping or another
mapping of the same file, and an address or port marked as not applicable.
Otherwise, |sat| reports how many mappings were added, updated and left
unchanged.

Share a Link
============

The address of the page contains the organization, the tab, the search, the
**Obsolete mappings** filter, the sorting, the page of the table and the open
panel, including the selected port or mapping. Reload the page, bookmark it,
or copy the address to share the same view with a colleague. Unsaved changes
in the form are not part of the address.

Whoever opens a link sees only the data that their own account may access. If
the selected address, port or mapping is no longer available, for example
because someone else deleted the mapping, |sat| shows the message **This
selection is no longer available in the current scope.**

The tool is linked to :ref:`Vulnerability exposure
<satayo-vulnerability-exposure>`:

* In the mapping form, the link next to a saved internal IPv4 destination
  (**View vulnerability exposure for** the address) opens the findings of
  that internal IP in Vulnerability exposure. The link is shown if you may
  view findings, and only when the form has no unsaved changes.
* In Vulnerability exposure, the public addresses under **External mappings**
  open the corresponding mapping in Exposure mapping, if you may edit the
  organization.
