The |ne| Operator runs the :term:`Classis Server` of a tenant as soon as the database of the tenant is of type
``External`` and the ``classisServer`` settings of the tenant name the credentials of the Classis Server on that
database. Nothing is installed with :command:`dnf`: the images of the Classis Server and of its Packages are part of
the |ne| release.

You configure the tenant that the |ne| installer created: it is the one whose Classis Server httpd publishes on
:file:`/classis`. Run the commands of this page on a |ne| node, where :command:`kubectl` is already configured, as
described in :ref:`kubernetes_architecture`.

.. _classis-server-prerequisites:

Prerequisites
~~~~~~~~~~~~~

- |ne| 4.52 or later.
- A PostgreSQL server that the pods of the |ne| Kubernetes cluster can reach on its port, by default ``5432``:

  - It accepts TLS 1.3 connections, with a certificate that names the host name or IP address you configure below.
    The Classis Server always verifies the certificate and its name, as libpq does with ``sslmode=verify-full``.
  - It has a database for the Classis Server, by default ``classis``, and a role that can log in to it with a
    password and create tables in its default schema. The Classis Server creates its own tables and applies the
    migrations of its schema at every start, but it never creates the database or the role.
  - Only one Classis Server uses the database.

- The PEM file of the Certificate Authority (CA) that signed the certificate of the PostgreSQL server.

.. note:: The Classis Server keeps in the database every enrolled host, its credentials and the state of its Agents.
   Include the database in your backups: |ne| does not back it up.

.. warning:: Once you set the database of a tenant to ``External``, you cannot set it back to ``Internal`` or remove
   it.

Tenant Lookup
~~~~~~~~~~~~~

The namespace of a tenant and its ``NetEyeTenant`` resource have the same name, ``neteye-tenant-<id>``. List the
tenants:

.. code-block:: neteye-console

   neteye# kubectl get neteyetenant -A
   NAMESPACE                NAME                     DISPLAY NAME   VERSION   DATABASE   PHASE   AGE
   neteye-tenant-txjy4kxy   neteye-tenant-txjy4kxy   Default        4.52      Internal   Ready   3d

The ``neteye-tenant-shared`` namespace is not a tenant. Store the name of the tenant in a variable, which the
commands below use:

.. code-block:: neteye-console

   neteye# TENANT=neteye-tenant-txjy4kxy

Database Secrets
~~~~~~~~~~~~~~~~

Create two Secrets in the namespace of the tenant: one with the role and the password of the Classis Server on
PostgreSQL, and one with the CA of the PostgreSQL server. To keep the password out of the shell history, write it
first in a file that only root can read, for example :file:`/root/classis-db-password`, without a trailing newline:

.. code-block:: neteye-console

   neteye# kubectl create secret generic classis-db -n "$TENANT" \
             --from-literal=username=classis --from-file=password=/root/classis-db-password
   neteye# kubectl create secret generic classis-db-ca -n "$TENANT" \
             --from-file=ca.crt=/root/postgresql-ca.crt
   neteye# rm /root/classis-db-password

The names of the Secrets and of their keys are free: the tenant names them in the next step. A change to one of
these Secrets later restarts the Classis Server, which then reads the new values.

Tenant Configuration
~~~~~~~~~~~~~~~~~~~~

Write the settings in a file, for example :file:`/root/classis-tenant-patch.yaml`. Replace the host name of the
PostgreSQL server, and the port and the database name if they differ from the defaults:

.. code-block:: yaml

   spec:
     database:
       type: External
       external:
         host: postgresql.example.com
         port: 5432
         caSecret:
           name: classis-db-ca
           key: ca.crt
     classisServer:
       dbConnection:
         dbName: classis
         usernameSecret:
           name: classis-db
           key: username
         passwordSecret:
           name: classis-db
           key: password

Then merge them into the tenant:

.. code-block:: neteye-console

   neteye# kubectl patch neteyetenant "$TENANT" -n "$TENANT" --type merge \
             --patch-file /root/classis-tenant-patch.yaml

.. warning:: Use :command:`kubectl patch` as shown, and never :command:`kubectl apply`. At every
   :command:`neteye install`, :command:`neteye update` and :command:`neteye upgrade`, the |ne| installer runs
   :command:`kubectl apply` with its own copy of the tenant, which has no ``database`` and no ``classisServer``.
   :command:`kubectl apply` removes the fields that the previous apply set and the new one lacks: after an apply of
   yours, the installer would try to remove the ``External`` database, which the |ne| Operator refuses, and the
   installer would fail. The fields set with :command:`kubectl patch` are not affected.

``spec.classisServer`` accepts the following optional settings too:

- **basePath**: the path under which the Classis Server answers, `/classis` by default. httpd publishes only
  `/classis`, so keep the default. The base path cannot change once the Classis Server runs.
- **logLevel**: the log filter of the Classis Server, `info` by default, for example `debug` while you troubleshoot.
- **logFormat**: `json`, the default, or `text`.

Classis Server Startup
~~~~~~~~~~~~~~~~~~~~~~

The |ne| Operator creates the Classis Server, its Service and its route on the Gateway of the tenant. The Classis
Server is ready when the tenant is in the ``Ready`` phase again:

.. code-block:: neteye-console

   neteye# kubectl get neteyetenant "$TENANT" -n "$TENANT"
   NAME                     DISPLAY NAME   VERSION   DATABASE   PHASE   AGE
   neteye-tenant-txjy4kxy   Default        4.52      External   Ready   3d
   neteye# kubectl get pods -n "$TENANT" -l app.kubernetes.io/name=classis-server
   NAME                              READY   STATUS    RESTARTS   AGE
   classis-server-7f958c8fbb-knsvz   1/1     Running   0          2m

While the |ne| Operator waits for a component, the tenant is in the ``NotReady`` phase and its message names what it
waits for, for example a missing Secret. See :ref:`classis-troubleshooting-server`.

Publication Through httpd
~~~~~~~~~~~~~~~~~~~~~~~~~

httpd publishes the Classis Server on :file:`/classis` of the |ne| web server. Configure it now, instead of waiting
for the next :command:`neteye update`:

.. code-block:: neteye-console

   neteye# neteye install --restrict-services-to httpd-classis

The command asks you to confirm that it does not run its dependencies, ``httpd`` and ``neteye-operator``: answer
``y``, since both are already installed. On a cluster, run the command on one node: it configures every node that
runs httpd, and reloads httpd only if its configuration changed. Check that the Classis Server
answers through httpd, with the |ne| root CA of the node, or with the CA that signed your own certificate if you
installed one, as described in :ref:`neteye-https-conf`:

.. code-block:: neteye-console

   neteye# curl -fsS -o /dev/null -w '%{http_code}\n' --cacert /root/security/ca/root-ca.crt \
             https://<neteye-fqdn>/classis/v1/install.sh
   200

Replace ``<neteye-fqdn>`` with the name of the |ne| web interface, the one of the cluster on a cluster.

Satellites
~~~~~~~~~~

The NGINX of every |ne| Satellite forwards :file:`/classis` to the Master, so a host that reaches only a
Satellite enrols through ``https://<satellite-fqdn>/classis``. The Satellite needs no change on |ne| 4.52, but it
must be able to resolve and reach the Master. See :ref:`icinga2-satellites-nginx-configuration` for the certificate
of the Satellite.

.. _classis-client-updates:

Updates of the Classis Client
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The Packages of the Classis Client come with the |ne| release: you do not upload them. The ``classis-packages``
image holds the Classis Client of the release of the Classis Server and the release before it, and the Classis
Server reads it every time it starts.

When a :command:`neteye update` or :command:`neteye upgrade` brings a new release of the Classis Server, the |ne|
Operator restarts it with the new Packages, and the Classis Server offers the newest Package to each Space. It
updates no host by itself: the hosts show the update as available until you update them, as described in
:ref:`classis-client-update`.
