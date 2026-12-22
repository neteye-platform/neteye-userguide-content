.. _satayo-rest-api:

|sat| REST API
~~~~~~~~~~~~~~

The **SATAYO REST API** allows technical integrations to retrieve and, when
authorized, insert |sat| findings for their tenant.

In the examples below, replace ``<satayo-host>`` with the host name of your
|sat| instance.

The API is available at the following base URL:

.. code-block:: text

    https://<satayo-host>/satayo/api/sdk/v0

Authentication
==============

The API uses OAuth 2.0 bearer tokens. Integrations authenticate as a
*service account* using the **client credentials** grant: there is no user
name or password involved, only a client ID and a client secret.

To obtain a client ID and secret for your integration, contact
|support|_ specifying which permissions the integration needs:

* **Read**: retrieve findings of your tenant. This is the standard access level
  for integrations.
* **Import**: insert or update findings. This is granted only on request.

.. warning::

   The client secret grants access to your findings. Store it in a secret
   manager or in an environment variable, never in source code or in a shared
   repository. If it is compromised, contact |support|_ to have it rotated.

Step 1: Request an Access Token
-------------------------------

Request a token from the |sat| identity provider, passing the client ID and
secret you received:

.. code-block:: bash

    export SATAYO_HOST=<satayo-host>
    export SATAYO_CLIENT_ID=<client-id>
    export SATAYO_CLIENT_SECRET=<client-secret>

    TOKEN=$(curl -s -X POST \
      "https://$SATAYO_HOST/satayo/auth/realms/satayo2/protocol/openid-connect/token" \
      -d grant_type=client_credentials \
      -d client_id="$SATAYO_CLIENT_ID" \
      -d client_secret="$SATAYO_CLIENT_SECRET" \
      | jq -r .access_token)

The response is a JSON object whose ``access_token`` field contains the token,
and whose ``expires_in`` field contains its validity in seconds. When the token
expires, request a new one in the same way.

If the client ID or secret is wrong, the identity provider answers with
``401`` and ``"error": "invalid_client"``.

Step 2: Call the API
--------------------

Send the token in the ``Authorization`` header of every request. For example,
to retrieve the first page of findings:

.. code-block:: bash

    curl -s -H "Authorization: Bearer $TOKEN" \
      "https://$SATAYO_HOST/satayo/api/sdk/v0/findings/all?limit=1" \
      | jq '{total, page, limit}'

The API returns ``200`` with the pagination information:

.. code-block:: json

    {
      "total": 218,
      "page": 1,
      "limit": 1
    }

A request without a valid token is rejected with ``401``.

Interactive API Documentation
=============================

The complete list of endpoints, parameters and data schemas is available in
the Swagger UI of your instance:

.. code-block:: text

    https://<satayo-host>/satayo/api/swagger/

Select the **SDK** specification to see the endpoints described in this page.
The raw OpenAPI document is available at
``https://<satayo-host>/satayo/api/sdk/v0/openapi.json``.

.. note::

   The Swagger UI and the OpenAPI document require authentication. Log in to
   the |sat| web interface first, then open the link in the same browser.
   Unauthenticated requests receive ``404``.

While you are logged in, the requests you send from the Swagger UI use your
personal account and its permissions, so you can try the API without a client
ID and secret. For scripts and integrations, always use a service account as
described in `Authentication`_: the API does not issue tokens for personal
accounts.

Common Request Options
======================

* **Pagination**: all list endpoints accept the ``page`` (default ``1``) and
  ``limit`` (default ``100``) query parameters, and return the ``total``
  number of matching findings together with the current ``page`` and
  ``limit``.
* **Closed findings**: only open findings are returned by default. Add
  ``includeclosed=true`` to include closed ones.
* **Tracing**: you can optionally pass a
  `W3C Trace Context <https://www.w3.org/TR/trace-context/#traceparent-header>`__
  ``traceparent`` header to correlate your requests with |sat| logs when
  contacting |support|_. Its format is
  ``00-<trace-id>-<parent-id>-<flags>``, where ``<trace-id>`` is 32 and
  ``<parent-id>`` is 16 random hexadecimal characters, and ``<flags>`` is
  ``01``, for example
  ``Traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01``.
  If your HTTP client or tracing library already generates this header, you
  do not need to set it manually.

Unknown query parameters are rejected with ``422``.

Examples
========

The following examples assume that ``$SATAYO_HOST`` and ``$TOKEN`` are set as
described in :ref:`satayo-rest-api`.

Retrieve Findings of a Given Type
---------------------------------

Each finding type has its own list endpoint, ``/findings/<type>``. For
example, to retrieve credential findings:

.. code-block:: bash

    curl -s -H "Authorization: Bearer $TOKEN" \
      "https://$SATAYO_HOST/satayo/api/sdk/v0/findings/credential?page=1&limit=100"

The API returns ``200`` with a paginated list:

.. code-block:: text

    {
      "total": 218,
      "page": 1,
      "limit": 100,
      "findings": [
        {
          "uid": "Y3JlZGVudGlhbC0zODM5",
          "finding_type": "credential",
          "username": "johndoe@mail.com",
          "resource": "https://www.bank.com/",
          "state": "Unassigned",
          ...
        },
        ...
      ]
    }

The Swagger UI lists the fields for each finding type. For example:

* ``GET /findings/ipv4_address`` returns ``is_external`` for each
  :ref:`IPv4 address <ipv4_address_item>`. You can filter and sort by this
  boolean field.
* ``GET /findings/ipv4_address_port_cve`` returns ``ip_address`` and, when
  available, ``port`` for each :ref:`CVE finding <cve_item>`. You can filter
  and sort by ``port``. For optional numeric fields such as this one, use
  ``is_empty`` or ``is_not_empty`` in a filter rule with ``"value": []``.
* ``GET /findings/vulnerability`` returns the scanner's assessment for each
  :ref:`Vulnerability finding <vulnerability_item>`, including
  ``vulnerability_severity`` and, when available, ``cvss_score`` and
  ``epss``. The API expresses ``epss`` as a percentage: ``12.5`` means
  12.5%. The ``num_cves`` field counts distinct CVE identifiers.

The same fields appear in the finding's details under ``info``, with one
exception: for a vulnerability, ``info.cve_ids`` lists the identifiers
instead of returning the count in ``num_cves``.

.. note::

   :ref:`DNS Entry <dns_entry_item>` list and detail responses no longer return
   the ``mail_server`` list. If your integration checked that list for
   ``mail_domain`` or ``mail_exchanger``, read the boolean ``is_mail_domain``
   or ``is_mail_exchanger``, respectively. Both can be ``true`` for one entry.

Retrieve a Single Finding
-------------------------

Use the finding ``uid`` to retrieve its details, including its history and
related findings:

.. code-block:: bash

    curl -s -H "Authorization: Bearer $TOKEN" \
      "https://$SATAYO_HOST/satayo/api/sdk/v0/finding/Y3JlZGVudGlhbC0zODM5"

The API returns ``200`` with an object containing the ``summary`` of the
finding, its ``info``, its ``history`` and its ``related_findings``.

Insert a Finding
----------------

.. note::

   Inserting findings requires a client with the **Import** permission.
   Read-only clients receive ``403``.

Findings are inserted, or updated if they already exist, with ``PUT``
requests. For example, to insert a credential finding for a user identified
by an email address:

.. code-block:: bash

    curl -s -X PUT \
      "https://$SATAYO_HOST/satayo/api/sdk/v0/findings/credentials" \
      -H "Authorization: Bearer $TOKEN" \
      -H "Content-Type: application/json" \
      -d '{
        "monitored_domain_id": 1,
        "tool_code": "toolA",
        "resource_url": "https://www.bank.com",
        "username": "johndoe@mail.com",
        "password": "1234",
        "hash": "03ac674216f3e15c761ee1a5e255f067953623c8b388b4459e13f978d7c846f4",
        "hash_algorithm": "SHA256"
      }'

The fields ``monitored_domain_id``, ``tool_code`` and ``username`` are
required; the others are optional. The API returns ``201`` if the finding was
created, or ``200`` if an existing finding was updated, with the identifier of
the finding in the body:

.. code-block:: json

    {
      "uid": "Y3JlZGVudGlhbC0zODM5"
    }

For IPv4 address and CVE findings, send the IP address in ``address``.
Omitting an optional field or setting it to ``null`` has a different effect
for these two requests:

* ``PUT /findings/ipv4_addresses``: omitting ``is_external`` or setting it
  to ``null`` preserves the existing classification. For a new finding,
  the default is ``true`` (external). Set it to ``false`` to mark the
  address as internal.
* ``PUT /findings/cves``: omitting ``port`` or setting it to ``null``
  creates or updates the finding for the address alone. It does not update
  a finding for the same CVE on a specific port of that address.

Insert or Update a Vulnerability
--------------------------------

With the **Import** permission, use ``PUT /findings/vulnerabilities`` to
report a scanner observation. Identify the affected address and any port
or CVE findings by UID. For example, to report an issue on a specific port,
send the following JSON body, replacing the organization ID, tool code and
placeholder UIDs with your own values:

.. code-block:: json

    {
      "organization_id": 1,
      "tool_code": "toolA",
      "target_uid": "<ipv4-finding-uid>",
      "port_uid": "<port-finding-uid>",
      "name": "Outdated web server",
      "vulnerability_severity": "high",
      "cve_uids": ["<cve-finding-uid>"],
      "cvss_score": 8.1,
      "epss": 12.5
    }

The required fields are ``organization_id``, ``tool_code``, ``target_uid``,
``name``, ``vulnerability_severity`` (``low``, ``medium``, ``high`` or
``critical``) and ``cve_uids``. Use the IPv4 Address finding's UID for
``target_uid``. Omit ``port_uid`` or set it to ``null`` to report an issue
on the address alone. Pass CVE **finding UIDs**, not CVE identifiers, in
``cve_uids``. Send ``[]`` if there are no related CVEs.

If you import a past scan, set ``observed_at`` to the time the scanner
detected the issue, in Unix seconds. It defaults to the current time.
The address, port and CVE findings must already exist at that time and
belong to the same organization and IPv4 address. Otherwise the API
returns ``422``.

SATAYO matches observations by organization, target, optional port and
normalized name. It ignores differences in case and leading or trailing
whitespace when comparing names. If a match exists, SATAYO updates it
(``200``). Otherwise, SATAYO creates a finding (``201``).

* Changing the normalized name or adding, removing or changing the port
  identifies a different finding without closing the original.
* Changing only ``cve_uids`` replaces the CVE links without changing the
  finding's UID.

To report mitigation or risk acceptance, set ``has_been_mitigated`` or
``accept_risk`` to ``true``. Both default to ``false``. SATAYO derives
``status`` from these flags, so do not send ``status`` in the request.

.. important::

   Each observation replaces the previous values. Send the complete list
   of CVE finding UIDs and repeat any optional values you want to keep.
   For example, omitting ``epss`` clears the previous score, and sending
   ``"cve_uids": []`` removes all CVE links from the vulnerability.
