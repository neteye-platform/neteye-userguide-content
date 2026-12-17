This page helps you find the cause when the Classis Server does not start, when a host does not enrol, or when a
host does not take an update. The commands on the |ne| node use the ``TENANT`` variable and the
``classis-server-cli`` function defined in :ref:`classis-client-installation`.

Diagnostic Sources
~~~~~~~~~~~~~~~~~~

.. csv-table::
   :header: "What", "Where"
   :widths: 30, 70

   "State of the Classis Server", "The phase and the message of the tenant:
   :command:`kubectl get neteyetenant $TENANT -n $TENANT -o jsonpath='{.status.phase} {.status.message}'`"
   "Log of the Classis Server", ":command:`kubectl logs -n $TENANT deploy/classis-server -c classis-server`"
   "State of the hosts", ":command:`classis-server-cli agent list`"
   "Log of a Linux host", ":command:`journalctl -u classis`, and :file:`/var/lib/classis/state/logs/`"
   "Log of a Windows host", ":file:`%ProgramData%\\classis\\state\\logs\\supervisor.<date>.log`, the only log on
   Windows"

The Classis Server logs in JSON by default. To read more detail, set **logLevel** to `debug` in
``spec.classisServer`` of the tenant, with :command:`kubectl patch` as in :ref:`classis-server-installation`, and
set it back to `info` afterwards.

.. _classis-troubleshooting-server:

Classis Server Start Failures
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

While the Classis Server is not ready, the tenant is in the ``NotReady`` or ``Failed`` phase, and its message contains
``classis-server:``. For example:

.. code-block:: neteye-console

   neteye# kubectl get neteyetenant "$TENANT" -n "$TENANT" -o jsonpath='{.status.phase} {.status.message}'
   NotReady Waiting for components: classis-server: waiting for Secrets: classis-db/password

.. csv-table::
   :header: "Message or symptom", "Cause and solution"
   :widths: 40, 60

   "``waiting for Secrets: <name>/<key>``", "A Secret or a key that ``spec.database`` or ``spec.classisServer``
   names does not exist in the namespace of the tenant. Create it, or correct the name in the tenant."
   "``waiting for the Gateway ... before the route classis-server attaches to it``", "The Gateway of the tenant is
   not ready yet. It usually resolves by itself; otherwise check the Gateway with
   :command:`kubectl get gateway -n $TENANT`."
   "The ``classis-server`` pod restarts, or stays not ready", "Read its log. The Classis Server waits up to 180
   seconds for PostgreSQL, then stops and names the host and the database. It stops at once, without waiting, when
   the password is wrong, the certificate of PostgreSQL does not verify against the CA of ``caSecret`` or does not
   name ``spec.database.external.host``, or the database does not exist."
   "The admission of the patch fails with ``spec.classisServer: Required value``", "The database is ``External``
   but the patch has no ``classisServer`` with ``usernameSecret`` and ``passwordSecret``: add them in the same
   patch."
   "``https://<neteye-fqdn>/classis/...`` answers ``404``", "httpd does not publish the Classis Server yet. Run
   :command:`neteye install --restrict-services-to httpd-classis`, and check that
   :file:`/etc/httpd/conf.d/neteye-classis.conf` exists on the nodes that run httpd."

.. _classis-troubleshooting-enrolment:

Enrolment Failures
~~~~~~~~~~~~~~~~~~

The install command stops at the first error and prints it. The most common ones are:

.. csv-table::
   :header: "Message", "Cause and solution"
   :widths: 40, 60

   "``curl: (60) SSL certificate problem: unable to get local issuer certificate``", "The host does not trust the
   CA of the |ne| web server, or of the Satellite. Add it to the trust store of the host, as described in
   :ref:`classis-client-installation`, and run the command again."
   "``curl: (22) The requested URL returned error: 404``", "The URL is not the one of the Classis Server: check that
   it ends with :file:`/classis`. If it does, httpd does not publish the Classis Server: see
   :ref:`classis-troubleshooting-server`."
   "``cannot enrol at <url>: registration refused with 401 Unauthorized``", "The enrolment key is wrong, was
   rotated, or its Space was deleted. The service is installed but the host is not enrolled, see below."
   "``registration refused with 429 Too Many Requests``", "The Classis Server refuses every host for five minutes,
   see :ref:`classis-troubleshooting-throttle`."
   "``this host is registered already``", "The Classis Client is already installed on the host. Enrol it with
   :command:`classis enrol`, see below."
   "``this host is enrolled already: <path>/state.json exists``", "The host is already enrolled. To enrol it again,
   in another Space for example, end the enrolment first, see below."
   "``run this from an elevated PowerShell``", "On Windows, open PowerShell with **Run as administrator**."
   "``this PowerShell offers no TLS 1.3 - install .NET Framework 4.8``", "Install the .NET Framework 4.8 on the
   Windows host."
   "``version 'GLIBC_2.32' not found``", "You installed a Classis Client older than 0.7.0 with ``--version`` on a
   Linux system that it does not support. Install the release of the Classis Server, without ``--version``."

.. rubric:: Enrolment After a Failed Installation

When the enrolment fails, for example with a wrong key, the install command leaves the Classis Client installed but
stopped, and running the install command again is refused. Print the key of the Space again on the |ne| node:

.. code-block:: neteye-console

   neteye# classis-server-cli enrol-command --space acme --os linux --url https://neteye.example.com/classis --with-key

The key is on the first line. Then, on the host, enrol it with the URL and the key of the install command:

.. code-block:: neteye-console

   # classis enrol https://neteye.example.com/classis cle1_acme_...
   enrolled in the space acme as 01a283cf-c802-774e-a166-4cdf5216d8ee
     state file: /var/lib/classis/state/state.json
     endpoint: wss://neteye.example.com/classis/v1/opamp
     the service is started, and starts at boot

On Windows, in an elevated PowerShell:

.. code-block:: powershell

   & "$env:ProgramData\classis\current\supervisor.exe" enrol https://neteye.example.com/classis cle1_acme_...

.. rubric:: New Enrolment of a Host

To move an enrolled host to another Space, or to enrol it again after you revoked it, end its enrolment, then enrol
it as above:

.. code-block:: neteye-console

   # classis service stop
   # classis reset

On Windows, run the same commands with :file:`supervisor.exe`, as above.

:command:`classis reset` deletes the state directory of the Classis Client, its credentials included, and asks for
a confirmation first. Revoke the old enrolment on the |ne| node too, with
:command:`classis-server-cli agent revoke`.

.. rubric:: Disconnected Hosts

If :command:`classis-server-cli agent list` shows the host as `disconnected`, check on the host that the service
runs, then read its log. A certificate that the host does not trust, or that does not name the host name of the
URL, appears as ``invalid peer certificate``, for example ``invalid peer certificate: UnknownIssuer``.

.. _classis-troubleshooting-throttle:

Hosts Refused With 429
~~~~~~~~~~~~~~~~~~~~~~

The Classis Server counts the refused credentials, such as a wrong enrolment key or the credentials of a revoked
host, by the address they come from. After 10 refusals within 60 seconds, it answers ``429 Too Many Requests`` to
every enrolment, connection and download from that address for 300 seconds.

Behind the |ne| web server or a Satellite, every host reaches the Classis Server from the same address. So a few
failed enrolments, or a revoked host that still runs the Classis Client and keeps trying to connect, make the Classis
Server refuse every host for five minutes: the hosts show as `disconnected` in
:command:`classis-server-cli agent list`, and the install command fails with ``429 Too Many Requests``. The hosts
already enrolled connect again by themselves afterwards.

To end it, stop the host that keeps failing: remove the Classis Client from every revoked host, as described in
:ref:`classis-client-installation`, and enrol with the right key the hosts whose enrolment failed. Then wait five
minutes.

.. _classis-troubleshooting-update:

Update Failures
~~~~~~~~~~~~~~~

:command:`classis-server-cli agent update` refuses an Agent and says why, for example:

.. csv-table::
   :header: "Message", "Cause and solution"
   :widths: 40, 60

   "``its Space has nothing to give: no Package and no Configuration``", "The Classis Server holds no Package for
   the Space. Check the log of the Classis Server and the ``packages`` init container of its pod, which copies the
   Packages: :command:`kubectl logs -n $TENANT deploy/classis-server -c packages`."
   "``Package not signed: ...``", "The Package that the Space would give has a file without a signature that
   verifies, and the Classis Server does not release it. Check the log of the Classis Server and of the
   ``packages`` init container, as for the previous message."
   "``Package not in repository: ...``", "The Package of the Space is not among the Packages that the Classis Server
   read when it started. At every start the Classis Server offers the newest Package to each Space: restart it
   with :command:`kubectl rollout restart deployment/classis-server -n $TENANT`, then update the host again."

If the command reports ``updated``, but after a few minutes **VERSION** still shows the old version and **UPDATE**
still shows the Package, the host refused or undid the update. Read the log of the host:

.. csv-table::
   :header: "Log message", "Cause and solution"
   :widths: 40, 60

   "``the downloaded artifact does not match its content hash``", "The file that the host downloaded differs from
   the Package that the Classis Server offered, for example because a device between the host and |ne| altered
   it. The host keeps running its version."
   "``refusing the package: the offer carries no signature``", "The Classis Server offered an unsigned Package,
   which the Classis Client never installs."
   "``rolling the Client back to its previous version``", "The new version did not start, or did not reach the
   Classis Server, three times in a row, and the Classis Client went back to the version it ran before. The log
   lines that precede the message say why."
   "``a self-update did not take effect``", "The service started another program than the new version. Check that
   the service of the host runs the Classis Client that the install command installed."

The **NOTE** column of :command:`classis-server-cli agent list` shows ``its Package is not in the repository`` when
the Package that the host was given is no longer available on the Classis Server. The host keeps running what it
has; update it to the Package that the **UPDATE** column shows.
