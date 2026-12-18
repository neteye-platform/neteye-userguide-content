Classis is made of two programs:

- The :term:`Classis Server` runs in the Kubernetes cluster of |ne|, one for each tenant, and the |ne| Operator
  deploys and configures it. It registers the hosts, keeps the list of the agents that run on them and offers them
  their updates.
- The :term:`Classis Client` runs as a service on each monitored host, on Linux or Windows. It keeps a connection
  open to the Classis Server, reports its state and installs the updates that the Classis Server offers it.

The two speak `OpAMP <https://opentelemetry.io/docs/specs/opamp/>`_, the Open Agent Management Protocol of
OpenTelemetry.

Concepts
~~~~~~~~

Space
   A :term:`Space (Classis)` groups the hosts that you enrol with the same enrolment key, for example the hosts of
   one site or of one customer. You create the Spaces of a Classis Server and print their enrolment keys with the
   ``classis-server-cli`` command, see :ref:`classis-client-installation`.

Enrolment
   A host joins a Space once, with the enrolment key of the Space. The Classis Server then gives the host its own
   credentials and an access token, which the Classis Client keeps in its state file. From then on the host never
   uses the enrolment key again, so you can rotate the key of a Space without enrolling its hosts again.

Agent
   The Classis Server lists *Agents*, each with an identifier of its own. Today each host runs one Agent, the
   Classis Client itself, whose type is ``supervisor``.

Package
   A signed release of the Classis Client. The Classis Client installs only a Package that it downloads from its own
   Classis Server and whose signature it can verify, then checks that the new version runs before it switches to it,
   and goes back to the previous version if it does not.

Architecture
~~~~~~~~~~~~

.. _figure-classis-architecture:

.. figure:: /core-modules/classis/overview/img/classis-architecture.svg
   :alt: The Classis Client on a host connects over HTTPS to the base path /classis of the NetEye web server,
         directly or through the NGINX of a Satellite. httpd forwards the requests to the Gateway of the tenant,
         which sends them to port 4320 of the Classis Server in the namespace of the tenant. The Classis Server
         stores its data in an external PostgreSQL database and reads its Packages from the classis-packages image.
         An administrator manages it with classis-server-cli through kubectl exec.

   The Classis Server in a |ne| cluster

The figure shows the path of the connection of a Classis Client to its Classis Server:

#. The Classis Client connects with HTTPS and TLS 1.3 to the base path :file:`/classis` of the |ne| web server, on
   port 443. A host that cannot reach the |ne| Master connects to the same path of a |ne| Satellite, whose NGINX
   forwards it unchanged to the Master. The Classis Client keeps a WebSocket connection open, so the Classis Server
   can reach it at any time without opening a connection to the host.
#. On the |ne| nodes, httpd forwards the base path to the Gateway of the tenant, on the host name
   ``classis.tenant-<id>.neteyelocal``.
#. The Gateway sends the requests to the *Agent plane* of the Classis Server, on port 4320 of the ``classis-server``
   Service in the namespace of the tenant.

The Classis Server keeps its data in a PostgreSQL database outside the cluster, and reads the Packages of the
Classis Client from the ``classis-packages`` image of the |ne| release every time it starts. Its *Operator plane*, a
REST API on port 4321, is not published outside the cluster. You manage the Classis Server with the
``classis-server-cli`` command, which you run inside its container with :command:`kubectl exec`.

Requirements and Limits
~~~~~~~~~~~~~~~~~~~~~~~

- Classis is available from |ne| 4.52.
- The |ne| Operator runs the Classis Server only for a tenant whose database is of type ``External``: you provide the
  PostgreSQL database, see :ref:`classis-server-installation`.
- httpd publishes the Classis Server of the tenant that the |ne| installer created.
- The Classis Client runs on 64-bit Linux and Windows hosts, see :ref:`classis-client-requirements`.
- The Classis Client manages only itself, as stated in the warning at the top of this page.
