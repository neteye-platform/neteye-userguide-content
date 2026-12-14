.. _satayo-mcp-server:

SATAYO MCP Server
~~~~~~~~~~~~~~~~~

.. warning::

   This is an :ref:`experimental feature <satayo-experimental-features>`: it
   can be changed or removed at any time, without prior notice.

The **SATAYO MCP Server** lets you connect an AI assistant, such as Claude Code,
to SATAYO, so that you can ask questions about your findings in natural
language, for example *"Which exposed credentials were found for my domains
in the last month?"*. The assistant retrieves the answer directly from
SATAYO.

The server uses the `Model Context Protocol (MCP)
<https://modelcontextprotocol.io>`__, an open standard supported by many AI
assistants and tools.

Key points:

* **Read-only**: the assistant can read your SATAYO data, but it cannot
  create, modify or delete anything.
* **Your own permissions**: you sign in with your SATAYO account, and the
  assistant sees exactly what you see in the same space of the SATAYO web
  interface, nothing more.
* **One space at a time**: each connection works on a single space. To use
  more than one space, add one server for each space, as described in
  `The Space`_.
* **No secret to manage**: you do not need an API key or a client secret.
  Signing in happens in your browser, on the usual SATAYO login page.

Requirements
============

To use the SATAYO MCP Server you need:

* A SATAYO account, the same you use to log in to the SATAYO web interface.
* The ID of the space you want to use, see `The Space`_.
* An AI assistant that supports remote MCP servers over **Streamable
  HTTP** transport, with **OAuth** authentication. SATAYO supports
  **version 2026-07-28** of the MCP specification, and also versions
  2025-11-25 and 2025-06-18. Clients that support only earlier versions of
  the specification cannot connect, so keep your assistant up to date.

Connection Settings
===================

These are the only settings you need to configure in your AI assistant.
Replace ``<satayo-host>`` with the host name of your SATAYO instance, and
``<space-id>`` with the ID of your space.

.. list-table::
   :widths: 30 70
   :header-rows: 1

   * - Setting
     - Value
   * - **Server URL**
     - ``https://<satayo-host>/satayo/api/mcp/v0/spaces/<space-id>``
   * - **Transport**
     - Streamable HTTP (often called just *HTTP*)
   * - **Authentication**
     - OAuth
   * - **OAuth Client ID**
     - ``satayo2-mcp``
   * - **OAuth Client Secret**
     - None, leave it empty
   * - **OAuth Callback URL**
     - Any address on ``http://localhost``, on any port

Most assistants find all the other information, such as the address of the
SATAYO login page, automatically.

.. note::

   The OAuth Client ID is required because SATAYO does not support the
   automatic registration of new clients. If your assistant does not let you
   set a Client ID, it cannot connect to SATAYO.

The Space
=========

SATAYO data is divided into spaces, and each space has its own data and
permissions. Every connection of the MCP server works on one space only: the
space is part of the **Server URL**, after ``/spaces/``. For example, the
Server URL of the space ``alpha`` is:

.. code-block:: text

    https://<satayo-host>/satayo/api/mcp/v0/spaces/alpha

To find the ID of your space, open the space in the SATAYO web interface and
look at the address bar of your browser: the space ID is the value of the
``space`` parameter, for example ``alpha`` in
``https://<satayo-host>/satayo/dashboard?space=alpha``. If the address does
not contain a ``space`` parameter, ask your SATAYO administrator for the ID
of your space.

If you work with more than one space, add one server for each space in your
AI assistant, each with its own name and Server URL, for example
``satayo-alpha`` and ``satayo-beta``.

.. note::

   In earlier versions, the space was selected by adding ``?space=<space-id>``
   to the Server URL. This form no longer works: if you configured the
   server this way, replace the Server URL with the one shown above, which
   contains ``/spaces/<space-id>``.

Example: Claude Code
====================

This example shows how to connect `Claude Code
<https://docs.claude.com/en/docs/claude-code/overview>`__ to SATAYO. Make
sure you are using a recent version of Claude Code.

Step 1: Add the Server
----------------------

Run the following command in a terminal, replacing ``<satayo-host>`` with the
host name of your SATAYO instance, and ``<space-id>`` with the ID of your
space:

.. code-block:: bash

    claude mcp add --transport http satayo \
      https://<satayo-host>/satayo/api/mcp/v0/spaces/<space-id> \
      --client-id satayo2-mcp \
      --callback-port 7777

The options mean:

* ``satayo``: The name you give to the server in Claude Code. You can choose
  any name. If you add a server for each space, give each one a different
  name, for example ``satayo-alpha``.
* ``--client-id satayo2-mcp``: The OAuth Client ID to use for signing in.
* ``--callback-port 7777``: The local port where Claude Code receives the
  result of the login. You can use any free port.

By default the server is available only to you, and only in the current
directory. To make it available in all your directories, add
``--scope user`` to the command.

Step 2: Sign In
---------------

Start Claude Code and type:

.. code-block:: text

    /mcp

Select the ``satayo`` server and choose to authenticate. Your browser opens
the SATAYO login page: log in with your SATAYO account as usual. When the
browser confirms that the authentication succeeded, go back to Claude Code.

You need to sign in only once: Claude Code keeps the connection active and
renews it automatically. If the session expires, run ``/mcp`` again and sign
in.

Step 3: Check the Connection
----------------------------

Run the following command in a terminal:

.. code-block:: bash

    claude mcp get satayo

If everything works, the output will show ``Status: ✔ Connected``. You can
also type ``/mcp`` in Claude Code and select the ``satayo`` server to see the
list of available tools.

Step 4: Ask Your Questions
--------------------------

You can now ask Claude Code about your SATAYO data in natural language. For
example:

* *"Use SATAYO to tell me which organizations and monitored domains I can
  see."*
* *"Show me the open credential findings in SATAYO, most recent first."*
* *"Are there any SATAYO findings related to the domain example.com?"*
* *"Summarize the SATAYO attack surface composition and tell me which
  findings I should look at first."*

The first time Claude Code uses a SATAYO tool, it will ask for your permission.
You can allow it once or for the whole session.

Sharing the Configuration with Your Team
----------------------------------------

To share the configuration with your team, create a file named
``.mcp.json`` in the root folder of your project, with the following
content:

.. code-block:: json

    {
      "mcpServers": {
        "satayo": {
          "type": "http",
          "url": "https://<satayo-host>/satayo/api/mcp/v0/spaces/<space-id>",
          "oauth": {
            "clientId": "satayo2-mcp",
            "callbackPort": 7777
          }
        }
      }
    }

To share more than one space, add one entry under ``mcpServers`` for each
space, each with its own name and ``url``.

This file does not contain any credentials, so you can safely commit it to your
repository. Each team member signs in with their own SATAYO account, as
described in `Step 2: Sign In`_, and sees only the data they are allowed to
see.

Other AI Assistants
===================

Any AI assistant that meets the `Requirements`_ can connect to SATAYO using
the `Connection Settings`_. The exact steps depend on the assistant: please
refer to its documentation on how to add a remote MCP server with OAuth
authentication.

To try the server without an AI assistant, you can use the `MCP Inspector
<https://github.com/modelcontextprotocol/inspector>`__, a tool that lets you
call the server manually:

.. code-block:: bash

    npx @modelcontextprotocol/inspector

In the MCP Inspector, select **Streamable HTTP** transport, enter the
**Server URL** and the **OAuth Client ID** from the `Connection Settings`_,
and connect.

Troubleshooting
===============

.. list-table::
   :widths: 40 60
   :header-rows: 1

   * - Problem
     - Solution
   * - The assistant reports that it needs authentication, or answers
       with ``401``
     - You are not signed in, or your session expired. In Claude Code, run
       ``/mcp`` and sign in again.
   * - The assistant answers with ``403``, or asks you to sign in again
       right after you signed in
     - Your sign-in does not include access to your spaces, for example
       because it was made with an earlier version of SATAYO. In Claude
       Code, run ``/mcp`` and sign in again.
   * - The assistant answers with ``400`` and ``space_required``
     - The Server URL does not contain the space. Use a Server URL that ends
       with ``/spaces/<space-id>``, as described in `The Space`_.
   * - The assistant answers with ``404`` and ``space_not_found``
     - The space ID in the Server URL is wrong, or you cannot access that
       space. Check the space ID, as described in `The Space`_.
   * - The assistant answers with ``503`` and ``space_not_ready``
     - The space is being updated. Wait a few minutes and try again.
   * - The SATAYO login page shows ``Client not found``
     - The OAuth Client ID is wrong. Set the OAuth Client ID
       ``satayo2-mcp``, as described in `Connection Settings`_.
   * - The SATAYO login page shows ``Invalid parameter: redirect_uri``
     - The callback URL of your assistant is not on ``localhost``.
       Configure the assistant to use a callback URL on ``http://localhost``.
   * - The assistant reports ``Unsupported protocol version``
     - Your assistant supports only versions of the MCP specification older
       than 2025-06-18. Update it to the latest version.
   * - The assistant cannot register a client, or asks for a Client ID
     - Set the OAuth Client ID ``satayo2-mcp``, as described in
       `Connection Settings`_.
   * - Questions do not return results
     - Ask the assistant to call the ``whoami`` tool to check which
       organizations and monitored domains you can see in the space of the
       Server URL.
