.. _satayo_findings:

SATAYO Findings
~~~~~~~~~~~~~~~

Findings represent the result of the analysis performed on evidence
collected during regular SATAYO scans. The frequency of running scans is defined in
a dedicated :ref:`scan-by-type` section.

The search process is based on the asset domains that are identified,
mapped, and configured during the onboarding phase with a SATAYO
analyst. These domains define the monitoring perimeter and
serve as the foundation for detecting relevant findings.

The evidence is gathered from publicly accessible sources and
correlated to identify elements that contribute to the organization’s
external exposure. This exposure is represented through the
**Attack Surface Index**, a numerical value calculated based on the
collected evidence and associated findings.

The index ranges from **0 to 100**, where **0** indicates no detected
exposure and **100** represents the maximum level within the scoring
model. Higher values indicate a broader external attack surface, meaning
a greater amount of publicly available information and potentially
exploitable elements.

The value of the index is also influenced by the size and digital
footprint of the organization. Larger organizations with more domains,
services, and publicly accessible assets may naturally present higher
index values.

With each new scan, newly identified findings are compared with those
previously detected. This ensures that the list is continuously updated,
highlighting new elements while maintaining visibility on existing ones
and their current status.

Findings are grouped into three main categories:

- **Infrastructure**
- **Data Files & People**
- **Deep & Dark Web**

These categories reflect different areas of exposure and collectively
contribute to the evaluation of the organization’s Attack Surface Index.

A dedicated Findings page provides a complete and up-to-date list of all
detected findings. The structure and details of this page are described
in the following sections.


Working with the Findings Page
==============================

All detected findings are available on a dedicated **Findings** page,
which provides a consolidated view of the evidence identified during
SATAYO scans. This page allows you to explore and review findings
across the monitored environment and to focus on the areas that require
attention.

Findings can be filtered to narrow the scope of the analysis. Users may
limit the view to a specific **organization** (when associated with
multiple organizations) or focus on a particular **domain** within the
monitored perimeter, using the
:ref:`organization and domain selector <satayo-organization-selector>` in the
header. Findings can also be filtered by their **type**,
which helps identify specific categories of exposure. The full range of
finding types is described in the following chapters.

In the advanced filter panel, select :guilabel:`Is empty` to show findings
where the value is missing or :guilabel:`Is not empty` to show findings
where the value is present. For numeric fields, these filters are available
only if the field is optional. For example, you can filter a
:ref:`CVE <cve_item>` score or port this way, but not the port number of a
:ref:`Port finding <port_item>`, which always has a value.

Additional filtering options allow findings to be viewed according to
their related **ticket attributes**, such as ticket **status** or
**priority**. In general, tickets are created and managed as part of the
regular workflow used to process and address detected findings.

Each finding is associated with an identifier that indicates the type of
issue detected. These identifiers are not unique and should be understood
as attributes used to categorize findings rather than as individual
reference numbers.

Related Findings and Breadcrumbs
--------------------------------

Select a row in the findings table to open its preview. Under **Related
Findings**, the preview lists the types of related findings and the count for
each type.

.. figure:: satayo-items/img/ipv4-address-details-example.png
   :alt: IPv4 Address table with the selected address's preview open

   For the selected address, **Is External** shows :guilabel:`Yes` and
   **Mapped IP** shows ``-``. The **# CVE** count matches the five CVE
   findings in the preview.

Select a type or its count to see the related findings of that type in the
same tab. The related table keeps your organization, monitored domain and
:ref:`time machine <satayo-time-machine>` date, but starts without the
original table's filters.

.. figure:: satayo-items/img/ipv4-address-related-detail-example.png
   :alt: Related CVE findings with a dash in the first Port cell and port numbers in the other four rows

   One CVE finding applies to the address alone. The other four apply to
   specific ports.

Select a row in the related table to preview that finding. From its preview
you can follow another related type. Close the preview to return to its table,
or close the related table to return to the finding you followed it from.

The breadcrumb above the table shows the path you took. In the example below,
select :guilabel:`CVE-2026-10003` to return to the finding's preview, or
:guilabel:`CVE` to return to the CVE table.

.. figure:: satayo-items/img/related-findings-navigation.png
   :alt: Breadcrumb: Findings / CVE / CVE-2026-10003 / Related – IPv4 Address

   The CVE preview beside its related IPv4 Address table.

Select :guilabel:`Findings` to start again with the default filters. When space
is limited, the **…** menu shows hidden steps. You can also use your browser's
:guilabel:`Back` and :guilabel:`Forward` buttons.

A shared link opens the current related table and any open row preview. The
recipient can return to the finding that opened that table, but the link does
not include your earlier steps or the original table's filters. If you change
the organization, domain or date and that finding is no longer visible, |sat|
returns you to the main findings table.

|

.. _satayo-mappings-on-findings:

Mapped IPs
----------

The **Mapped IP** column shows the internal destinations that the
:ref:`exposure mappings <satayo-exposure-mapping>` record behind a public
endpoint. You can see them on a finding even if you cannot open the
Exposure mapping tool: you only need access to the finding.

The column is shown in the :ref:`IPv4 Address <ipv4_address_item>`,
:ref:`DNS Entry <dns_entry_item>`, :ref:`Port <port_item>` and
:ref:`Service <service_item>` tables. It lists only the destinations that are
IP addresses, with their ports. A DNS entry or a service shows the mappings of
the addresses that its name resolves to. A port or a service shows only the
mappings that cover its port.

In the IPv4 Address table, you can filter and sort by **Mapped IP**. In the
other tables, you cannot filter or sort by this column.

In the preview, **Mapped IP** shows all the destinations, hostnames included.
For an IPv4 address or DNS entry, a mapping that covers only some public ports
shows those ports before the destination, for example
``443 → 10.0.0.5:8443``. When a DNS name resolves to more than one address,
each line starts with its public address. **Whitelisted IPs** shows the
permitted sources; :guilabel:`Anyone` means there is no source restriction.
Select :guilabel:`See N more` to expand a long list of destinations or sources.

.. note::

   Mappings have no history: on a finding that you view with the
   :ref:`time machine <satayo-time-machine>`, the mappings describe the current
   configuration.


.. _satayo-findings-by-ticket:

Link to the Findings of a Ticket
--------------------------------

Inside |sat|, you can see the findings of a ticket with the filters of the
**Findings** page, using the **Ticket ID** field. When you are outside
|sat|, for example in a ticket, an e-mail or another tool, you can instead
use a short link that opens all the findings related to a ticket:

.. code-block:: text

   https://<your SATAYO host>/satayo/findings?ticket=<TICKET-KEY>

For example, ``.../satayo/findings?ticket=SAT-123``, which you can use to
refer to the findings of a ticket from wherever you work on it. The link
opens the **Findings** page with the ticket filter already applied, the same
filter you would set by hand.

The filter is then visible, and you can change it like any other filter:

- the :guilabel:`1 Advanced` label above the table shows that an advanced
  filter is active;
- the advanced filter panel shows the rule **Ticket ID** | **Is in**, with
  the ticket selected in the list of values.

.. tip::

   After the page opens, its address changes to a longer URL that contains
   the filter. You can bookmark or share that URL, or the short link, to open
   the same view again.


.. _dns_entry_item:

DNS Entry
=========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `Search Open Technical Databases: DNS/Passive DNS <https://attack.mitre.org/techniques/T1596/001/>`__
   - `Gather Victim Network Information: Domain Properties <https://attack.mitre.org/techniques/T1590/001/>`__
   - `Active Scanning: Wordlist Scanning <https://attack.mitre.org/techniques/T1595/003/>`__

The DNS Entry findings list all subdomains discovered for each configured monitored domain.
A DNS entry, like an IP address, is a human-readable name that corresponds to one or more IP
addresses, making it easier to identify and remember. It is one of the starting points for
SATAYO’s exposure assessment analysis, and it can provide valuable information about the
services and applications running on a network. DNS entries are identified through multiple
techniques during SATAYO scans, such as DNS resolution/subdomain enumeration or
**Stealer Logs**.

.. note::

   The domain sub-types — *Suspicious*, *Correlated*, *Similar*, *TLD*, and *Phishing* — listed in
   the :ref:`scan-by-type` table refer to the configured monitored domain itself, not to the
   DNS Entry findings described here.

DNS Entry findings act as **aggregators**: each finding collects related evidence discovered under the
same domain. Currently, a DNS Entry finding can aggregate **Services**, **Mail**, **SSL/TLS certificates**,
**Email addresses**, and **Stealer Logs** related to the same domain, as well as the
:ref:`IPv4 addresses <ipv4_address_item>` it resolves to. A DNS entry also links to
:ref:`CVE findings <cve_item>` on those addresses, even when no port is specified.

Two independent Yes/No columns describe the DNS entry's role in e-mail delivery.
You can sort or filter by either column:

- **Mail Domain** is *Yes* if the entry publishes MX records. In the preview,
  **Mail Servers** lists the hosts named in those records. Select the linked
  :guilabel:`Yes` to open their DNS entries in a new tab. If none of the hosts
  has a DNS Entry finding, *Yes* is not a link.
- **Mail Server** is *Yes* if an MX record from a DNS Entry finding in the same
  monitored domain names this host. Select :guilabel:`Yes` in the preview to
  open the domains it receives mail for in a new tab.

For example, if the MX record for ``example.com`` points to ``example.com``
by name, both columns show *Yes*. If it points only to ``mx.example.com``,
``example.com`` is still a mail domain, but it need not be a mail server.

When you open an older saved link, |sat| converts a filter on one mail role to
its Yes/No equivalent. A filter that selected both roles, or a sort on the old
**Mail Server** list, is dropped; review those links before reusing them.

When a domain publishes an **SPF** or a **DMARC** record, the finding details show two rows for each
record:

- **SPF status** / **DMARC status** — the result of the scanner's check of the record:
  :guilabel:`Valid` if it reported no problem, otherwise the number of errors and warnings.
  :guilabel:`See more` lists the error first, then the warnings.
- **SPF value** / **DMARC value** — :guilabel:`See more` shows the record split into its parts:
  each SPF term as a tag, and each DMARC tag next to its value. This overview offers further
  insight into the SPF and DMARC policies.

Every DNS Entry finding carries a **severity** field that reflects how sensitive it is:

- **UNASSIGNED** — the default level, assigned until the finding has been reviewed and reclassified.
  Its mere existence doesn't pose a risk, so it does not contribute directly to the
  :abbr:`EAIV (Exposure Assessment Index Value)` score.
- **RISK ACCEPTED** — the resource is considered low risk.
- **POTENTIALLY CRITICAL** — the resource may pose a significant risk and warrants review.
- **CRITICAL** — the resource is a high-value target, such as an intranet website, password manager,
  private cloud, or administrative page.

The last three levels are assigned when a DNS entry is found through a Stealer Log, based on the type
of website recorded in the log. The severity classification is assigned by SATAYO but can be
adjusted on request if the assigned level does not reflect the actual sensitivity of the resource.

When a DNS entry is found to be archived in the `Wayback Machine <https://web.archive.org/>`__,
SATAYO provides links to the corresponding archived snapshots. This allows an analyst to view
historical information about the domain, such as content that was previously published and may
no longer be available on the live site.

|

.. _ipv4_address_item:

IPv4 Address
============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595 Active Scanning: Scanning IP Blocks <https://attack.mitre.org/techniques/T1595/001/>`__
   - `T1590 Gather Victim Network Information: IP Addresses <https://attack.mitre.org/techniques/T1590/005/>`__
   - `T1595 Active Scanning: Wordlist Scanning <https://attack.mitre.org/techniques/T1595/003/>`__
   - `T1596 Search Open Technical Databases: DNS/Passive DNS <https://attack.mitre.org/techniques/T1596/001/>`__

The **IP** column shows the IPv4 address. In the table and the preview,
**Is External** shows how the address was classified when the finding was
recorded: a check mark and :guilabel:`Yes` for an external address, or
:guilabel:`No` for an internal one. You can sort and filter by **Is External**.

SATAYO does not infer this classification from the address or its
:ref:`mappings <satayo-mappings-on-findings>`. Even if your installation
hides internal addresses imported from SATAYO 1, you can still see
**Is External** and findings classified as internal.

The **# CVE** column counts related :ref:`CVE findings <cve_item>`, not
unique CVE identifiers. A finding on the address alone counts even if there
are no open ports. A finding on a specific port counts only if the matching
:ref:`Port finding <port_item>` is open.

|

.. _port_item:

Port
====

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1596 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__
   - `T1592 Gather Victim Host Information: Software <https://attack.mitre.org/techniques/T1592/002/>`__
   - `T1592 Gather Victim Host Information: Client Configurations <https://attack.mitre.org/techniques/T1592/004/>`__


Each **port item** complements an IPv4 address item and represents an exposed port on which a service or application at the IP address is listening.


.. _registry_item:

Registry
========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595 Active Scanning: Scanning IP Blocks <https://attack.mitre.org/techniques/T1595/001/>`__
   - `T1596 Search Open Technical Databases: WHOIS <https://attack.mitre.org/techniques/T1596/002/>`__
   - `T1590 Gather Victim Network Information: IP Addresses <https://attack.mitre.org/techniques/T1590/005/>`__

The **registry item** consists of the subnet blocks where the retrieved found IP address resides.
The addresses inside are scanned to see if there are other resolvable domains that, if found, are added to the list of domains and constitute an additional base for future scans and analysis.


.. _cve_item:

CVE
===

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595 Active Scanning: Vulnerability Scanning <https://attack.mitre.org/techniques/T1595/002/>`__
   - `T1596 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__
   - `T1592 Gather Victim Host Information: Software <https://attack.mitre.org/techniques/T1592/002/>`__
   - `T1592 Gather Victim Host Information: Firmware <https://attack.mitre.org/techniques/T1592/003/>`__
   - `T1592 Gather Victim Host Information: Client Configurations <https://attack.mitre.org/techniques/T1592/004/>`__

   Resource Development

   - `T1588 Obtain Capabilities: Vulnerabilities <https://attack.mitre.org/techniques/T1588/006/>`__

   Initial Access

   - `T1190 Exploit Public-Facing Application <https://attack.mitre.org/techniques/T1190/>`__


A :abbr:`CVE (Common Vulnerabilities and Exposures)` finding identifies a
known vulnerability on an IPv4 address, with or without a specific port.
For example, if SATAYO reports the same CVE on ``192.0.2.10`` and on
``192.0.2.10:443``, these are two separate findings. A single
:ref:`Vulnerability finding <vulnerability_item>` can refer to both.

In the CVE table, **Port** follows **IP Address**. You can sort and filter
by **Port**. The preview shows the address and, when available, the port.
To distinguish the two kinds of findings in the current view, select
**Port** in the advanced filter panel and choose an operator without
entering a value:

- :guilabel:`Is empty` shows findings on the address alone. The **Port**
  column displays ``-``.
- :guilabel:`Is not empty` shows findings on a specific port.

With the :ref:`time machine <satayo-time-machine>` active, ``-`` can also
mean that SATAYO had not yet recorded the port at the selected time.

A CVE finding on the address alone relates to the
:ref:`IPv4 Address <ipv4_address_item>` finding and the
:ref:`DNS entries <dns_entry_item>` that resolve to that address, even if
no port is open. It does not relate to any :ref:`Port <port_item>` or
:ref:`Service <service_item>` finding.

For each vulnerability, SATAYO provides a link to the `U.S. National Vulnerability Database (NVD) <https://nvd.nist.gov/>`_,
maintained by the National Institute of Standards and Technology (NIST), where detailed technical information about the CVE can be found.

When available, SATAYO also provides links to publicly known exploits or Proof-of-Concept (PoC) implementations associated with the vulnerability.

Additional contextual indicators are included to help prioritize remediation:

- **KEV (Known Exploited Vulnerabilities)** — Indicates whether the vulnerability
  is listed in the catalog maintained by the `Cybersecurity and Infrastructure Security Agency (CISA) <https://www.cisa.gov/known-exploited-vulnerabilities-catalog>`_,
  which tracks vulnerabilities that are known to be actively exploited in the wild.

- **EPSS (Exploit Prediction Scoring System)** — A data-driven `model <https://www.first.org/epss/model>`_
  that estimates the probability that a vulnerability will be exploited in real-world attacks.
  The EPSS model produces a probability score expressed as a percentage (0–100%).
  The higher the score, the greater the likelihood that the vulnerability will be exploited.

EPSS is managed by `Forum of Incident Response and Security Teams (FIRST) <https://www.first.org/epss/>`_,
and SATAYO is included in the official list of EPSS-supported vendors.


.. _vulnerability_item:

Vulnerability
=============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595 Active Scanning: Vulnerability Scanning <https://attack.mitre.org/techniques/T1595/002/>`__
   - `T1596 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__
   - `T1592 Gather Victim Host Information: Software <https://attack.mitre.org/techniques/T1592/002/>`__
   - `T1592 Gather Victim Host Information: Firmware <https://attack.mitre.org/techniques/T1592/003/>`__
   - `T1592 Gather Victim Host Information: Client Configurations <https://attack.mitre.org/techniques/T1592/004/>`__

   Resource Development

   - `T1588 Obtain Capabilities: Vulnerabilities <https://attack.mitre.org/techniques/T1588/006/>`__

   Initial Access

   - `T1190 Exploit Public-Facing Application <https://attack.mitre.org/techniques/T1190/>`__

A **Vulnerability** finding describes an issue reported by a scanner on an
internal or external IPv4 address. Unlike a :ref:`CVE finding <cve_item>`,
it can cover several CVE identifiers or none at all.

On the **Findings** page, select :guilabel:`Vulnerability` as the finding
type. **Source** identifies the scanner. **IP:Port** shows the address alone
(e.g. ``192.0.2.10``) or the address and the affected port
(e.g. ``192.0.2.10:443``). To filter by port number, select **Port** in the
advanced filter panel.

The scanner assigns a **Severity** of :guilabel:`Low`, :guilabel:`Medium`,
:guilabel:`High` or :guilabel:`Critical`. **Status** describes how the
organization has addressed the issue, independently of **Ticket State**
and **Ticket Priority**:

- :guilabel:`Open` means the issue has not been mitigated and its risk has
  not been accepted.
- :guilabel:`Mitigated` means the scanner reports that the issue has been
  mitigated. This status takes precedence if the risk was also accepted.
- :guilabel:`Risk accepted` means the organization has accepted the risk.
  The preview shows the **Risk Acceptance Comment** when available.

A mitigated finding can still appear in the default list. A closed finding
is hidden by default and has no **Status** (``-``).

Prioritize Vulnerabilities
--------------------------

To review the most severe open issues, filter **Status** by :guilabel:`Open`
and **Severity** by :guilabel:`High` or :guilabel:`Critical`. You can then
sort by the scores provided by the scanner for each vulnerability. SATAYO
shows ``-`` for a missing score, not zero. It does not calculate **CVSS**
or **EPSS** from the linked CVE findings.

- **CVSS** (Common Vulnerability Scoring System) is the base severity score,
  from 0 to 10.
- **EPSS** (Exploit Prediction Scoring System) estimates the likelihood of
  exploitation as a percentage. For example, to show values above 50%,
  select **EPSS** and :guilabel:`Is more than` in the advanced filter panel
  and enter ``50``, not ``0.5``.
- **VPR** (Vulnerability Priority Rating) indicates how urgently the issue
  needs remediation given current threats.
- **RPI** (Remediation Priority Index) expresses the scanner's remediation
  priority on a scale from 0 to 100.

Review the Evidence
-------------------

Select a row to open the preview. Compare **Discovery Date**, when the
scanner first reported the issue, with **Last Seen**, when it most recently
reported it. When available, **Plugin Output** shows the scanner's evidence
and **Solution** describes the recommended action.

Under **Related Findings**, follow the links to the affected
:ref:`IPv4 Address <ipv4_address_item>`, the :ref:`Port <port_item>` if
specified, and any CVE findings the scanner referenced.

The **# CVE** column counts distinct identifiers, listed under **CVE IDs**
in the preview. For example, if the scanner references the same CVE on
``192.0.2.10`` and ``192.0.2.10:443``, **Related Findings** lists two CVE
findings but **# CVE** shows ``1``.


.. _service_item:

Service
=======

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1596 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__
   - `T1592 Gather Victim Host Information: Software <https://attack.mitre.org/techniques/T1592/002/>`__
   - `T1592 Gather Victim Host Information: Client Configurations <https://attack.mitre.org/techniques/T1592/004/>`__


A **service item** represents a specific service or application exposed over HTTP on a particular port of an IP address and identified by a domain.

It is always associated with a domain, because the domain is a determining factor in request routing. The HTTP server may use the domain to route
requests to the appropriate virtual host or service.

It provides information about the exposed HTTP service and web server, including:

- Open ports **with** SSL/TLS enabled
- Open ports **without** SSL/TLS enabled

Also **service metadata**, such as:

- HTML title
- meta-generator
- maintainer email addresses
- exposed server headers
- unencrypted protocols in use
- detected technologies
- **robots.txt** content
- **HTTP methods** supported by the service

The **robots.txt** file is publicly accessible and fetched without interacting with any protected
area of the service, making it a passive reconnaissance source. It is intended to instruct search
engine crawlers which paths should or should not be indexed, but in doing so it can unintentionally
reveal internal paths, administrative panels, or other resources not meant for public disclosure.
Reviewing its content helps an analyst identify information that is being unintentionally exposed.

The **HTTP methods** supported by the service are shown as informational context rather than as a
finding. Knowing which methods are available — such as ``GET``, ``POST``, ``PUT``, ``DELETE``, or
``OPTIONS`` — helps an analyst identify the service's attack surface and assess the risk associated
with methods that are not required for normal operation.


Linked Domains
==============

The following five finding types are grouped in this category because they all refer to domains.
For each detected domain, information such as registrant, country, and creation date is shown.
If SATAYO finds MX record details or blacklist presence, this information is also shown.


.. _domain_suspicious_item:

Domain Suspicious
-----------------

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1590 Gather Victim Network Information: Domain Properties <https://attack.mitre.org/techniques/T1590/001/>`__

A **Domain suspicious item** shows domains classified as suspicious because they contain the company name.


.. _domain_correlated_item:

Domain Correlated
-----------------

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1590 Gather Victim Network Information: Domain Properties <https://attack.mitre.org/techniques/T1590/001/>`__

A **Domain correlated item** shows domains related to the main domain.
The correlation may result from similar elements present in DNS records.


.. _domain_phishing_item:

Domain Phishing
---------------

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1590 Gather Victim Network Information: Domain Properties <https://attack.mitre.org/techniques/T1590/001/>`__

The **Domain phishing item** shows known malicious domains or URLs that are currently performing phishing activities.


.. _domain_similar_item:

Domain Similar
--------------

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1590 Gather Victim Network Information: Domain Properties <https://attack.mitre.org/techniques/T1590/001/>`__

The **Domain similar item** shows all registered domains similar to the main one.
These domains could be used for phishing activities.
If a domain was registered recently, chances are that it can be used for malicious purposes.


.. _domain_tld_item:

Domain TLD
----------

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1590 Gather Victim Network Information: Domain Properties <https://attack.mitre.org/techniques/T1590/001/>`__

The **Domain TLD item** shows all top-level domains registered with the same base name as the main domain.


.. _stealer_logs_item:

Stealer Logs
============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595 Active Scanning <https://attack.mitre.org/techniques/T1595/>`__
   - `T1597 Search Closed Sources <https://attack.mitre.org/techniques/T1597/>`__

The **Stealer Logs** item is a collection (logs) of compromised data associated with your monitored domain, distributed
through underground marketplaces. They originate from infections caused by “stealer” malware (often delivered via
trojanized or cracked software) which exfiltrates data from infected systems, including browser-stored credentials,
session cookies, autofill data, and other locally stored secrets.

.. _email_address_item:

Email Address
=============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1589.002 Gather Victim Identity Information: Email Addresses <https://attack.mitre.org/techniques/T1589/002/>`__
   - `T1586.002 Compromise Accounts: Email Accounts <https://attack.mitre.org/techniques/T1586/002/>`__

The **Email Address** item shows the email address belonging or related to a domain under analysis.
It indicates whether an account with that email address was present in a stealer log, data breach, or paste.

Email addresses shown here were retrieved by SATAYO through the acquisition of compromised data from multiple sources:
**Stealer Logs** (collections of compromised data, distributed by third parties through underground marketplaces),
**Data Breaches** (incidents in which information is exposed to unauthorized parties),
and **Pastes** (collections of data posted on external paste sites, such as Pastebin).

For each email address found, SATAYO can also provide information about:

- **Social Networks and Web Sites**: social networks, platforms, and other web sites — such as LinkedIn, GitHub, Amazon, etc. — where accounts related to the monitored email address have been detected
- **Extra Attributes**: additional data associated with the email address, such as profile information discovered in data breaches.

.. _resource_item:

Resource
========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1589.001 Gather Victim Identity Information: Credentials <https://attack.mitre.org/techniques/T1589/001/>`__
   - `T1597 Search Closed Sources <https://attack.mitre.org/techniques/T1597/>`__

The **Resource item** represents a finding associated with a specific **URL**.
A resource is reported when it is referenced in an entry of a :ref:`stealer log <stealer_logs_item>` containing a username or password for an account associated with that specific URL.

.. _account_item:

Account
=======

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1589.003 Gather Victim Identity Information: Credentials <https://attack.mitre.org/techniques/T1589/003/>`__
   - `T1589.002 Gather Victim Identity Information: Email Addresses <https://attack.mitre.org/techniques/T1589/002/>`__

   Credential Access

   - `T1078.003 Valid Accounts: Local Accounts <https://attack.mitre.org/techniques/T1078/003/>`__
   - `T1078.002 Valid Accounts: Domain Accounts <https://attack.mitre.org/techniques/T1078/002/>`__
   - `T1078.001 Valid Accounts: Default Accounts <https://attack.mitre.org/techniques/T1078/001/>`__
   - `T1586.002 Compromise Accounts: Email Accounts <https://attack.mitre.org/techniques/T1586/002/>`__


An **Account item** represents an online account associated with your organization that has been identified in
compromised data sources, such as :ref:`stealer logs <stealer_logs_item>` or data breaches. Accounts are flagged when
they appear in a stealer log or breach containing exposed credentials or session information.

For each account found, SATAYO provides information about:

- Username associated with the account
- The resource associated with the account (if present)
- Presence in stealer logs/data breaches and related email addresses (if present)

It is recommended to verify the authenticity of any account found in this section and take immediate action by resetting credentials and enabling multi-factor authentication if available.


.. _account_password_item:

Account password
================

If credentials for an :ref:`account <account_item>` are found in a :ref:`stealer log <stealer_logs_item>` or
data breach, SATAYO provides information about them in the account password finding. If the
password comes from a data breach, it can either be in plaintext or hashed format. If it comes from a stealer log, it
is always in plaintext format. In any case, if credentials are found, it is recommended to reset the password
immediately and enable multi-factor authentication if available.

Should the password be reused across multiple services, it is highly recommended to change the password for all
accounts with the same email address and using the same credentials immediately to avoid potential compromise of other
accounts.


.. _data_breach_item:

Data Breach
===========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1589.001 Gather Victim Identity Information: Credentials <https://attack.mitre.org/techniques/T1589/001/>`__
   - `T1589.002 Gather Victim Identity Information: Email Addresses <https://attack.mitre.org/techniques/T1589/002/>`__
   - `T1589.003 Gather Victim Identity Information: Employee Names <https://attack.mitre.org/techniques/T1589/003/>`__

   Resource Development

   - `T1586.001 Compromise Accounts: Social Media Accounts <https://attack.mitre.org/techniques/T1586/001/>`__
   - `T1586.002 Compromise Accounts: Email Accounts <https://attack.mitre.org/techniques/T1586/002/>`__
   - `T1586.003 Compromise Accounts: Cloud Accounts <https://attack.mitre.org/techniques/T1586/003/>`__

   Initial Access

   - `T1078.001 Valid Accounts: Default Accounts <https://attack.mitre.org/techniques/T1078/001/>`__
   - `T1078.002 Valid Accounts: Domain Accounts <https://attack.mitre.org/techniques/T1078/002/>`__
   - `T1078.003 Valid Accounts: Local Accounts <https://attack.mitre.org/techniques/T1078/003/>`__
   - `T1078.004 Valid Accounts: Cloud Accounts <https://attack.mitre.org/techniques/T1078/004/>`__

The **Data Breach item** helps analysts identify breached data findings linked to corporate identities.
It shows corporate accounts mapped to the analyzed organization that appear in external data breach scenarios.

A data breach is a security incident in which information is exposed to unauthorized parties.
A breached account represents the presence of one or more corporate accounts in an external data breach.

For each data breach found, SATAYO provides information about:

- **Name**: Unique data breach identifier.
- **Title**: Data breach title.
- **Domain**: Domain of the primary website the breach occurred on.
- **Description**: Overview of the breach.
- **Breach Date**: Date when the breach originally occurred.
- **Last Update**: The date and time the breach was modified.
- **Compromised accounts**: Total number of compromised accounts loaded into the data breach.
- **Compromised data**: Nature of the data compromised in the data breach.
- **Spread**: Whether the data breach is not very widespread, moderately widespread or very widespread.
- **Typology**: Whether the data breach contains low-criticality data, moderately critical data or highly critical data.
- **Complexity**: Whether the data breach contains no complexity measures, medium level of complexity measures or high level of complexity measures.
- **Accounts**: Total number of compromised corporate accounts associated with the data breach.

The following flags provide additional data breach context:

- **Verified**: Data breach legitimacy has been validated with reasonable confidence.
- **Fabricated**: The data breach likely did not originate from the claimed source, but it may still contain real personal data.
- **Sensitive**: Data breach visibility is restricted due to the nature of the exposed context.
- **Retired**: Data breach was removed from active circulation/search in the source system.
- **Spam**: Data breach is primarily linked to targeted spam activity rather than a direct system compromise.


.. _paste_item:

Paste
=====

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1589.001 Credentials <https://attack.mitre.org/techniques/T1589/001/>`__
   - `T1589.002 Email Addresses <https://attack.mitre.org/techniques/T1589/002/>`__
   - `T1589.003 Employee Names <https://attack.mitre.org/techniques/T1589/003/>`__

   Resource Development

   - `T1586.001 Social Media Accounts <https://attack.mitre.org/techniques/T1586/001/>`__
   - `T1586.002 Email Accounts <https://attack.mitre.org/techniques/T1586/002/>`__
   - `T1586.003 Cloud Accounts <https://attack.mitre.org/techniques/T1586/003/>`__

   Initial Access

   - `T1078.001 Default Accounts <https://attack.mitre.org/techniques/T1078/001/>`__
   - `T1078.002 Domain Accounts <https://attack.mitre.org/techniques/T1078/002/>`__
   - `T1078.003 Local Accounts <https://attack.mitre.org/techniques/T1078/003/>`__
   - `T1078.004 Cloud Accounts <https://attack.mitre.org/techniques/T1078/004/>`__

A **Paste item** represents the presence of one or more corporate email addresses on an external paste site, such as Pastebin.

For each paste found, SATAYO provides information about:

- The website that is the source of the paste.
- The link to the specific paste.
- The date on which the paste was published.
- Which email addresses are present in that paste.


.. _social_media_item:

Social Media
============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1593.001 Social Media <https://attack.mitre.org/techniques/T1593/001/>`__

   Resource Development

   - `T1586.001 Social Media Accounts <https://attack.mitre.org/techniques/T1586/001/>`__

The **Social Media item** represents an account on a social network or another online platform
that uses the name, domain, or identity of the monitored organization. Such an account may
legitimately represent the organization, or it may have been created by a third party to
simulate its identity, with the goal of establishing trust relationships with victims and
preparing social engineering or phishing activities.

Each finding corresponds to a single account profile and is identified by its **URL**, which
links to the profile on the external platform so that it can be reviewed directly.

For each account found, SATAYO provides information about:

- **Time**: the date on which the account was detected.
- **Name**: the platform hosting the account, such as a social network, a code-sharing site, or another online service.
- **Category**: the type of platform on which the account was detected, for example coding, business, or social networking.
- **Url**: the address of the account profile on the external platform.
- **Full name**: the display name shown on the profile.
- **Username**: the account handle used on the platform.
- **Biography**: the profile description published on the account.
- **External URL**: an additional address referenced from the profile, such as a personal or corporate website.
- **Business Account**: whether the platform marks the account as a business profile.
- **Business Category**: the business classification declared on the profile, when the account is a business profile.

Platforms expose different sets of attributes, therefore some of these fields may be empty
for a given account.

.. _sandboxes_item:

Sandboxes
=========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595 Active Scanning <https://attack.mitre.org/techniques/T1595/>`__
   - `T1591 Gather Victim Org Information <https://attack.mitre.org/techniques/T1591/>`__
   - `T1597.001 Search Closed Sources: Threat Intel Vendors <https://attack.mitre.org/techniques/T1597/001/>`__
   - `T1593.002 Search Open Websites/Domains: Search Engines <https://attack.mitre.org/techniques/T1593/002/>`__

   Initial Access

   - `T1566.001 Phishing: Spearphishing Attachment <https://attack.mitre.org/techniques/T1566/001/>`__
   - `T1566.002 Phishing: Spearphishing Link <https://attack.mitre.org/techniques/T1566/002/>`__

The **Sandboxes item** represents evidence found within public malware sandboxes
and related to the monitored organization. A sandbox "detonates" files (purposefully
launches them in controlled virtual environments) to track their activity and
communications, producing detailed reports that include files opened, created,
and written, registry keys set, domains contacted, and more.

Evidence is detected using dedicated **YARA rules**, preconfigured by the team of
analysts and built from the monitoring scope and intelligence requirements defined
with the customer during onboarding.

For each item, SATAYO provides information about:

- The URL of the analyzed evidence.
- The country from which the file was uploaded.
- The size and extension of the file.

This finding may include malicious artifacts that reference the monitored
organization, as well as generic files uploaded to sandboxes by unaware users.
When confidential or critical files are uploaded, the associated report includes
guidance on how to properly mitigate the exposure.


.. _deep_dark_web_item:

Deep & Dark Web
===============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1591.004 Gather Victim Org Information: Identify Roles <https://attack.mitre.org/techniques/T1591/004/>`__
   - `T1597 Search Closed Sources <https://attack.mitre.org/techniques/T1597/>`__
   - `T1596.005 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__
   - `T1593.001 Search Open Websites/Domains: Social Media <https://attack.mitre.org/techniques/T1593/001/>`__
   - `T1593.002 Search Open Websites/Domains: Search Engines <https://attack.mitre.org/techniques/T1593/002/>`__
   - `T1593.003 Search Open Websites/Domains: Code Repositories <https://attack.mitre.org/techniques/T1593/003/>`__

The **Deep & Dark Web item** contains evidence retrieved by SATAYO from Deep & Dark Web sources,
such as leak forums, onion sites, illegal marketplaces, and social networks.
The analysis is performed using several keywords related to the analyzed domain.
For each item found, the link to the mention and a snippet of its content are provided.


.. _bug_bounty_item:

Bug Bounty
==========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595.002 Active Scanning: Vulnerability Scanning <https://attack.mitre.org/techniques/T1595/002/>`__

The **Bug Bounty item** shows evidence of occurrences related to monitored domains found within
the `Open Bug Bounty <https://www.openbugbounty.org/>`_ portal. The portal allows an organization
to manage the Vulnerability Disclosure activity in a coordinated way with the researchers who discover it.


.. _github_item:

GitHub
======

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1593.003 Search Open Websites/Domains: Code Repositories <https://attack.mitre.org/techniques/T1593/003/>`__

The **GitHub item** shows information deemed interesting obtained from GitHub repositories related to the
monitored domain. It is possible that some files may contain confidential information.
Items such as users, passwords, certificate keys, configuration files, and log files were searched.
The link to the repository and the evidence found can be viewed in the list.


.. _published_file_item:

Published File
===============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1594 Search Victim-Owned Websites <https://attack.mitre.org/techniques/T1594/>`__

The **Published File item** shows files found on the analyzed domain with an extension deemed interesting.
For each file found, SATAYO provides information such as the title, author, creation date, and size.

It is recommended to check the contents of these files and remove them from the Internet if they contain
confidential information. The link to the file is provided so that it can be verified.


.. _phone_number_item:

Phone Number
============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1594 Search Victim-Owned Websites <https://attack.mitre.org/techniques/T1594/>`__

The **Phone Number item** shows every phone number published within the institutional website
of the analyzed domain. It is suggested not to publish direct telephone numbers of personnel
working within the organization, as they could favor the activity of a social engineer.

For each phone number found, SATAYO provides information such as:

- **Prefix**: the country code associated with the phone number, along with the country name.
- **Phone**: the phone number as published on the website.
- **Name**: the name of the person or office associated with the phone number, when available.
- **Subtitle**: additional context about the role or department associated with the phone number, when available.
- **Location**: the address associated with the phone number, when available.
- **Source**: the link to the page on which the phone number was found.

Some of these fields may be empty, depending on the information published on the source page.


.. _storage_item:

Storage
=======

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1593.003 Search Open Websites/Domains: Code Repositories <https://attack.mitre.org/techniques/T1593/003/>`__
   - `T1596 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__

   Discovery

   - `T1619 Cloud Storage Object Discovery <https://attack.mitre.org/techniques/T1619/>`__

The **Storage item** represents a publicly exposed storage resource belonging to the organization, such as an Amazon S3, Google Cloud Storage, or Azure Blob Storage.
When a storage resource is found to be publicly accessible, its internal content is listed.

For each storage resource found, SATAYO provides information about:

- The URL of the storage resource.
- The type of storage resource (e.g. S3 bucket).
- The number of files it contains.

Storage findings represent publicly exposed storage resources that may contain leaked files or sensitive data.
They expand the investigation surface for company-related data leak exposure.


.. _credit_card_item:

Credit Card
===========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1589 Gather Victim Identity Information <https://attack.mitre.org/techniques/T1589/>`__
   - `T1597 Search Closed Sources <https://attack.mitre.org/techniques/T1597/>`__

   Impact

   - `T1657 Financial Theft <https://attack.mitre.org/techniques/T1657/>`__

The **Credit Card item** represents a credit card issued by the monitored organization and offered for sale
within an underground marketplace. Cards are stolen through a multitude of techniques, including phishing
campaigns, data breaches, sniffing on public Wi-Fi networks, and physical cloning at ATMs.

Each finding corresponds to a single card published by a seller, and it is identified by the marketplace on
which it was detected together with the identifier assigned to the listing.

.. note::

   This finding is available only to credit institutions that issue credit cards.

For each card detected, SATAYO provides information about:

- **Inserted**: the date on which the card was detected within the marketplace.
- **Source**: the marketplace on which the card is offered for sale.
- **Source ID**: the identifier assigned to the listing by the marketplace.
- **Bank**: the name of the institution that issued the card, as declared by the seller.
- **Hidden CC**: the partial card number published by the seller. Marketplaces usually mask most of the digits and expose only the initial part, which identifies the issuing circuit and the institution.
- **Card Type**: the type of card declared within the listing.
- **Expiration Date**: the expiration date of the card. Cards that are still valid represent a more urgent risk, as they can be used for fraudulent transactions.
- **CVR**: the validity rate declared for the card, expressed as a percentage. Sellers use this value to indicate how likely the card is to be still usable.
- **Reviews**: the feedback published within the marketplace about the listing or the seller.
- **Country**, **State**, **City** and **ZIP**: the geographic information associated with the card.
- **Seller DB**: the name of the archive the seller attributes the card to. The same archive is often used to sell several cards originating from the same compromise.
- **Seller Tag**: the nickname used by the seller within the marketplace.
- **Seller Rate**: the reputation score of the seller within the marketplace.
- **Price**: the price at which the card is offered for sale.

The following flags indicate which additional data is offered for sale together with the card, without
disclosing its content:

- **CVV**: whether the card verification value is included.
- **Holder Name**: whether the name of the cardholder is included.
- **Date of birth**: whether the cardholder's date of birth is included.
- **SSN**: whether the social security number of the cardholder is included.
- **EMail**: whether the email address of the cardholder is included.
- **Phone**: whether the phone number of the cardholder is included.
- **Address**: whether the address of the cardholder is included.

More data associated with the card increases the risk of fraud, identity theft, and social engineering
attacks against the cardholder. It is recommended to block or reissue the cards detected in this section
and to inform the cardholder of the exposure.


.. _mobile_app_item:

Mobile App
==========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1592.002 Gather Victim Host Information: Software <https://attack.mitre.org/techniques/T1592/002/>`__

The **Mobile App item** shows organization-related mobile applications uploaded to the Play Store or other
third-party stores.

Applications are scanned periodically, and different versions of the same application may be visible.
For each application found, SATAYO provides information about:

- The version of the application.
- Whether an antimalware engine detected malware in that version.

If malware is detected in a version, it is flagged, helping analysts identify potentially malicious or risky
mobile applications associated with the organization.


.. _blacklist_domain_item:

Blacklist Domain
=================

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1596.005 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__

The **Blacklist Domain item** shows organization-related domains that are listed in external blacklists,
identified from the blacklist records associated with a domain.

The presence of a domain within a blacklist can compromise the provision of services and
damage the organization's reputation:
if browsers or organizations enforce controls such as content filtering,
connections to a blacklisted domain may be terminated or refused.
Reviewing these findings allows a threat intelligence analyst to assess the reputational and operational risk
associated with a blacklisted domain and take appropriate remediation action.

Several blacklists allow the removal of a resource to be requested once its reputation has been verified.


.. _blacklist_ip_item:

Blacklist IP
============

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1596.005 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__

The **Blacklist IP item** shows organization-related IP addresses that are listed in external blacklists,
identified from the blacklist records associated with an IP address.

For each finding, SATAYO reports the blacklisted IP address, the type of blacklist it appears in, and
any additional data provided by the blacklist source, such as the reason for the listing.

The presence of an IP address within a blacklist can compromise the provision of services and
damage the organization's reputation:
if mail servers or organizations enforce controls such as reputation filtering,
messages and connections originating from a blacklisted IP address may be rejected or silently dropped.
Reviewing these findings allows a threat intelligence analyst to assess the reputational and operational risk
associated with a blacklisted IP address and take appropriate remediation action.

Several blacklists allow the removal of a resource to be requested once its reputation has been verified.

Each Blacklist IP finding is correlated with the :ref:`IPv4 Address finding <ipv4_address_item>` for the
same IP address, so an analyst can navigate from an IP address to its blacklist records and back.


.. _ssl_tls_item:

SSL/TLS
=======

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1595.002 Active Scanning: Vulnerability Scanning <https://attack.mitre.org/techniques/T1595/002/>`__
   - `T1596.003 Search Open Technical Databases: Digital Certificates <https://attack.mitre.org/techniques/T1596/003/>`__
   - `T1592.002 Gather Victim Host Information: Software <https://attack.mitre.org/techniques/T1592/002/>`__

The **SSL/TLS item** shows the certificates presented by the exposed services discovered on
domain-related IPs, together with the outcome of every check performed on them. Checks may return
evidence of expired certificates or of the use of obsolete and insecure cryptographic algorithms.

Each item lists the certificate's identifying data (subject and issuer, serial number, validity
dates, alternative names, signature and public key algorithm, key size), the certificate itself in
PEM form, and the individual checks performed on it.

Every check carries its own severity: **CRITICAL**, **HIGH**, **MEDIUM** or **LOW** for a
certificate defect, or **OK** where the check passed.


.. _ransomware_item:

Ransomware
==========

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1591 Gather Victim Org Information <https://attack.mitre.org/techniques/T1591/>`__
   - `T1597 Search Closed Sources <https://attack.mitre.org/techniques/T1597/>`__
   - `T1597.002 Search Closed Sources: Purchase Technical Data <https://attack.mitre.org/techniques/T1597/002/>`__

   Initial Access

   - `T1199 Trusted Relationship <https://attack.mitre.org/techniques/T1199/>`__

The **Ransomware item** reports victims published on ransomware leak sites worldwide.

For each victim, SATAYO provides:

- **Publication date**: date the victim's information was published on the leak site.
- **Group**: the ransomware gang that claimed the attack.
- **Sector**: industry the victim operates in.
- **Country**: country where the victim is located.


.. _favicon_item:

Favicon
=======

.. admonition:: MITRE ATT&CK Techniques

   The following MITRE ATT&CK techniques are used to classify this finding:

   Reconnaissance

   - `T1593.002 Search Open Websites/Domains: Search Engines <https://attack.mitre.org/techniques/T1593/002/>`__
   - `T1594 Search Victim-Owned Websites <https://attack.mitre.org/techniques/T1594/>`__
   - `T1596.005 Search Open Technical Databases: Scan Databases <https://attack.mitre.org/techniques/T1596/005/>`__

The **Favicon item** shows hosts that do not belong to the organization but serve up a favicon
matching one of the organization's legitimate favicons. Favicons act as a fingerprint: using
search engines such as Shodan, SATAYO identifies other hosts on the internet that reuse the same
icon, potentially revealing additional assets related to the organization.

A match found on a foreign host can indicate:

- an unknown in-house asset that was not a part of the configured monitoring perimeter;
- a partner or a CDN legitimately delivering organization-branded content;
- a service that copies the organization's appearance, as is common with phishing sites that
  reuse a legitimate favicon to appear more trustworthy to potential victims.
