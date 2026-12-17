.. _satayo-internet-facing-mappings:

Internet Facing Mappings
~~~~~~~~~~~~~~~~~~~~~~~~

Use :menuselection:`Settings / Data enrichment / Internet facing mappings`
to record which internal hosts and ports sit behind a public IP address or
domain, and which sources may reach them. |sat| shows this port forwarding
information (:abbr:`DNAT (Destination Network Address Translation)`) on
:ref:`matching findings <satayo-mappings-on-findings>`. Recording a mapping
does **not** change your firewall rules.

You can manage mappings if you can edit roles or have the global permission
to edit all organizations in the current space. Each space has one shared
list of up to 1,000 manual mappings.

If your installation shows internal IPs imported from the SATAYO 1 DNAT
configuration, those entries appear above the manual mappings, grouped by
public IPv4 address. They are read-only: saving manual changes does not
alter them. Each imported note appears below its internal address. For ports
and **IP Whitelisting**, :guilabel:`See note` points to those notes and
:guilabel:`Not recorded` means no note is available. Neither value means
that all ports or sources are allowed.

To add a manual mapping:

#. Select :guilabel:`Add external entry`. Under **External**, choose a finding
   from the suggestions or enter a public IPv4 address, IPv6 address, or domain.
#. Under **Port**, leave :guilabel:`Any` to cover all public ports, or enter
   individual ports or ranges, such as ``443`` or ``8000-8010``. Entries for
   the same address or domain must use non-overlapping public ports. If one
   entry uses :guilabel:`Any`, it must be the only entry for that address or
   domain.
#. If only certain sources may reach the endpoint, turn on the switch under
   **IP Whitelisting**. Enter at least one source IP address or a network in
   :term:`CIDR` notation, such as ``192.0.2.0/24``. Leave the switch off if
   any source may connect.
#. Under **Internal**, enter the destination IPv4 or IPv6 address. Specify its
   ports or leave :guilabel:`Any`. Select :guilabel:`Add row` for each
   additional destination behind the same endpoint.
#. Select :guilabel:`Save mappings` to save all changes to the list.

For example, if ``portal.example.com`` forwards public port ``443`` to port
``8443`` on ``10.0.0.5``, the DNS entry's preview shows
``443 → 10.0.0.5:8443`` under **Mapped internal IP**.

Removing the last destination also removes the external entry. If someone
else saves the list while you are editing, |sat| will not overwrite their
changes. Reloading the latest list discards your unsaved edits.
