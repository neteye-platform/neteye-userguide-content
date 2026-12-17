You install the :term:`Classis Client` on a host with one command, which the Classis Server prints for you: it
downloads the Classis Client from the Classis Server, installs it as a service, enrols the host in a
:term:`Space (Classis)` and starts the service. The Classis Server must already run, as described in
:ref:`classis-server-installation`.

.. _figure-classis-enrolment:

.. figure:: /core-modules/classis/client-installation/img/classis-enrolment.svg
   :alt: The administrator creates a Space and prints the install command with classis-server-cli. The host runs
         it: it downloads the install script and the signed Classis Client from the Classis Server, enrols with the
         enrolment key of the Space at /v1/enrol, gets an access token at /v1/token, and opens a WebSocket to
         /v1/opamp with the token. Later, agent update makes the Classis Server offer a new Package, which the
         Classis Client downloads, verifies, starts on probation and commits.

   The enrolment and the update of a host

.. _classis-client-requirements:

Requirements
~~~~~~~~~~~~

The Classis Client runs on the following 64-bit (``amd64`` and ``arm64``) Linux systems, with systemd:

.. csv-table::
   :header: "Operating system", "Versions"
   :widths: 60, 40

   "Red Hat Enterprise Linux", "8, 9, 10"
   "Debian", "12, 13"
   "Ubuntu LTS", "24.04, 26.04"
   "SUSE Linux Enterprise Server", "15 SP7, 16"

On Windows, the Classis Client runs on 64-bit (AMD64) systems, and the install command needs Windows PowerShell 5.1
and :file:`tar.exe`, which Windows Server 2019 and later include, and the .NET Framework 4.8, which Windows Server
2022 and later include: on Windows Server 2019, install the .NET Framework 4.8 first.

On Linux, the install command needs :command:`curl`, :command:`tar`, :command:`tr`, :command:`mktemp`,
:command:`uname`, :command:`id`, :command:`getent`, :command:`useradd`, :command:`ln` and :command:`chmod`, and the
printed command runs the install script with :command:`sudo`. A minimal installation, or a container image, can lack
some of them, :command:`curl` and :command:`sudo` first of all: install them before.

The host must also:

- Reach the |ne| web server, or a |ne| Satellite, on port 443 with HTTPS. The Classis Client speaks TLS 1.3 only.
  Windows Server 2019, which has no TLS 1.3, downloads the Classis Client over TLS 1.2, and then the Classis Client
  connects with TLS 1.3 as on every other host.
- Trust the CA that signed the certificate of the |ne| web server, or of the NGINX of the Satellite, as described
  in the next section. The install command does not add a CA and does not skip the verification of the certificate.
- Run the install command as root on Linux, with :command:`sudo`, or from an elevated PowerShell on Windows. As root
  on a host without :command:`sudo`, remove ``sudo`` from the printed command.

|ne| CA in the Trust Store
~~~~~~~~~~~~~~~~~~~~~~~~~~

By default, the certificate of the |ne| web server is signed by the |ne| root CA, which every |ne| node holds in
:file:`/root/security/ca/root-ca.crt`. If you installed a certificate of your own, as described in
:ref:`neteye-https-conf`, the host must trust the CA that signed it instead. Copy the CA to the host, then add it to
the trust store of the operating system:

- On Red Hat Enterprise Linux:

  .. code-block:: neteye-console

     # cp neteye-root-ca.crt /etc/pki/ca-trust/source/anchors/
     # update-ca-trust

- On SUSE Linux Enterprise Server:

  .. code-block:: neteye-console

     # cp neteye-root-ca.crt /etc/pki/trust/anchors/
     # update-ca-certificates

- On Debian and Ubuntu, where the file name must end with :file:`.crt`:

  .. code-block:: neteye-console

     # cp neteye-root-ca.crt /usr/local/share/ca-certificates/
     # update-ca-certificates

- On Windows, in an elevated PowerShell:

  .. code-block:: powershell

     Import-Certificate -FilePath .\neteye-root-ca.crt -CertStoreLocation Cert:\LocalMachine\Root

Space Creation
~~~~~~~~~~~~~~

``classis-server-cli`` runs in the container of the Classis Server. On a |ne| node, store the name of the tenant in a
variable, as described in :ref:`classis-server-installation`, and define a shell function that runs the command
there with :command:`kubectl exec`:

.. code-block:: neteye-console

   neteye# TENANT=neteye-tenant-txjy4kxy
   neteye# classis-server-cli() { kubectl exec -n "$TENANT" deploy/classis-server -c classis-server -- \
             /usr/local/bin/classis-server-cli "$@"; }

The examples on this page and in :ref:`classis-troubleshooting` use this function.

Then create the Space:

.. code-block:: neteye-console

   neteye# classis-server-cli space create acme

The name of a Space has 1 to 32 letters, digits or ``_``, starts and ends with a letter or a digit, and is unique
regardless of case. The command prints the enrolment key of the Space, which starts with ``cle1_``. Anyone who holds
the key can enrol a host in the Space: keep it as you keep a password. :command:`classis-server-cli space list`
lists the Spaces.

Install Command
~~~~~~~~~~~~~~~

Print the command for the operating system of the host, with the URL at which the host reaches the Classis Server:
``https://<neteye-fqdn>/classis`` for a host that reaches the |ne| web server, or
``https://<satellite-fqdn>/classis`` for a host behind a Satellite:

.. code-block:: neteye-console

   neteye# classis-server-cli enrol-command --space acme --os linux --url https://neteye.example.com/classis
   curl --proto '=https' --tlsv1.3 -fsS 'https://neteye.example.com/classis/v1/install.sh' | sudo sh -s -- --url 'https://neteye.example.com/classis' --key 'cle1_acme_...'

For a Windows host, use ``--os windows``: the command is a PowerShell one-liner that downloads
:file:`install.ps1`. The ``--url`` option is required, because the Classis Server does not know the names under
which the hosts reach it.

By default, the command installs the release of the Classis Server. With ``--version``, for example
``--version 0.6.0``, it installs an older release that the Classis Server still holds, for example to test an
update on a few hosts. The Linux Classis Client 0.6.0 needs glibc 2.39 or later, so it does not start on Red Hat
Enterprise Linux 8 and 9, Debian 12 or SUSE Linux Enterprise Server 15 SP7.

Installation on the Host
~~~~~~~~~~~~~~~~~~~~~~~~

Copy the printed command and run it on the host, as root or from an elevated PowerShell. It ends with:

.. code-block:: none

   enrolled in the space acme as 01a283ce-b9f5-70de-91bd-8c3fdaccd286
     state file: /var/lib/classis/state/state.json
     endpoint: wss://neteye.example.com/classis/v1/opamp
     the service is started, and starts at boot
   Installed and enrolled: the service runs and starts at boot.

The warning ``no configuration at /var/lib/classis/supervisor.toml`` printed before it is expected: the Classis
Client runs on its defaults, connects to the Classis Server it enrolled at and trusts the CAs of the operating
system.

The command installs:

.. csv-table::
   :header: "", "Linux", "Windows"
   :widths: 20, 40, 40

   "Service", "``classis.service``, run by the ``classis`` system account", "``classis``, run by ``LocalSystem``"
   "Program", ":file:`/opt/classis`, and :file:`/usr/bin/classis`", ":file:`%ProgramData%\\classis`"
   "State and logs", ":file:`/var/lib/classis/state`", ":file:`%ProgramData%\\classis\\state`"

The state directory holds :file:`state.json`, with the credentials of the host, which only the service can read.

Host Check
~~~~~~~~~~

On a Linux host, the service is active and its log says that it connected:

.. code-block:: neteye-console

   # systemctl is-active classis
   active
   # journalctl -u classis -o cat | grep connected
   2026-12-17T11:41:33.172299Z  INFO opamp::client::ws: connected endpoint=wss://neteye.example.com/classis/v1/opamp

On a Windows host, :command:`Get-Service classis` shows the service as ``Running``, and the log is in
:file:`%ProgramData%\\classis\\state\\logs\\supervisor.<date>.log`.

On the |ne| node, the host appears in the list of the Agents of the Space, as ``healthy``:

.. code-block:: neteye-console

   neteye# classis-server-cli agent list --space acme
   AGENT                                 TYPE        HOST       CLIENT                                SPACE  VERSION  HEALTH   UPDATE  NOTE
   01a283ce-ba2e-700e-809c-f6f13fad50c9  supervisor  web01      01a283ce-b9f5-70de-91bd-8c3fdaccd286  acme   0.7.0    healthy  -

The columns are:

- **AGENT**: the identifier of the Agent, which the other commands take.
- **HOST**: the host name the Agent reports. **CLIENT** identifies the enrolment of the host: the Agents that share
  it run on the same host.
- **VERSION**: the version that runs on the host.
- **HEALTH**: `healthy` or `unhealthy` while the host is connected, `disconnected` otherwise.
- **UPDATE**: `-`, or the Package that the host can be updated to, for example `available: supervisor 0.7.0`.
- **NOTE**: a remark, for example when the Package of the Space is no longer available.

Without ``--space``, the command lists the Agents of every Space; with ``--json``, it prints them as JSON.

.. _classis-client-update:

Host Updates
~~~~~~~~~~~~

When the **UPDATE** column shows a Package, update one Agent, or every Agent of a Space:

.. code-block:: neteye-console

   neteye# classis-server-cli agent update 01a283ce-ba2e-700e-809c-f6f13fad50c9
   01a283ce-ba2e-700e-809c-f6f13fad50c9: updated
   neteye# classis-server-cli agent update --space acme

The Classis Client downloads the Package, verifies its content hash and its signature, starts the new version on
probation and keeps it once it connects to the Classis Server again; otherwise it goes back to the previous version.
After a few seconds, **VERSION** shows the new version and **UPDATE** shows `-`. If it does not, see
:ref:`classis-troubleshooting-update`.

Enrolment Key Rotation
~~~~~~~~~~~~~~~~~~~~~~

To replace the enrolment key of a Space, for example after it leaked, run
:command:`classis-server-cli space rotate-key acme`. The command prints the new key, and the old one enrols no host
from then on. The hosts already enrolled keep working.

Host Removal
~~~~~~~~~~~~

Revoke the host on the |ne| node, with the identifier of any of its Agents:

.. code-block:: neteye-console

   neteye# classis-server-cli agent revoke 01a283ce-ba2e-700e-809c-f6f13fad50c9
   01a283ce-ba2e-700e-809c-f6f13fad50c9: revoked

The Classis Server forgets the host and refuses its credentials from then on. Nothing changes on the host: remove
the Classis Client there too, right after you revoke it. A revoked host that keeps running tries to connect again
and again, and its refused attempts can make the Classis Server refuse every host for a few minutes, as described in
:ref:`classis-troubleshooting-throttle`. On Linux:

.. code-block:: neteye-console

   # classis service stop
   # classis service uninstall
   # rm -rf /opt/classis /var/lib/classis /usr/bin/classis

On Windows, in an elevated PowerShell:

.. code-block:: powershell

   & "$env:ProgramData\classis\current\supervisor.exe" service stop
   & "$env:ProgramData\classis\current\supervisor.exe" service uninstall
   Remove-Item -Recurse -Force "$env:ProgramData\classis"

To delete a whole Space, with its enrolment key, run :command:`classis-server-cli space delete acme`. The command
refuses a Space that still has hosts, unless you add ``--revoke-hosts``, which revokes them first.
