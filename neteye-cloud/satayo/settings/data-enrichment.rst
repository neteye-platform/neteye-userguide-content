.. _satayo-data-enrichment:

Data Enrichment
~~~~~~~~~~~~~~~

Under :menuselection:`Settings / Data enrichment`, select
:ref:`Internet facing mappings <satayo-internet-facing-mappings>` to record
which internal hosts receive traffic on each public port. You need global
**Edit** permission in the current space to manage mappings. When you open
a matching finding, you can see the destination host and port.

Each mapping has three parts.

* **External** specifies the public IP address or domain and the ports it
  accepts.
* **IP Whitelisting** lists the source IP addresses or networks that can
  connect. Leave the switch off if any source can connect.
* **Internal** specifies the destination IP addresses and ports behind the
  public endpoint.
