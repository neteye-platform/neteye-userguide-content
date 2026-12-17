.. _nodes_behind_proxy:

Nodes behind a Proxy
--------------------

Some software installed on the |ne| Nodes needs to have access to resources from the Internet.
In certain environments, however, the |ne| Nodes do not have direct Internet access and instead need
to pass through a proxy which forwards the requests to the wider web. In these cases you
need to configure some parts of |ne| so that the software can access the proxy.

Assume your |ne| Nodes need to pass through a proxy which has the settings below:

#. The proxy hostname is **proxy.example.com**
#. The proxy listens on port **12345**
#. The proxy uses basic authentication and valid credentials are:

   #. username: **myuser**
   #. password: **mypassword**

.. _nodes_behind_proxy_configuring_the_environment:

Configuring the environment
~~~~~~~~~~~~~~~~~~~~~~~~~~~

To add the proxy configuration for software like curl, wget, python, etc. the environment
variables need to be set accordingly. The variables should set in the environment by
creating the file :file:`/etc/profile.d/neteye-proxy.sh` and adding the following lines:

.. code:: bash

   #!/usr/bin/env bash

   export http_proxy=http://<proxy_username>:<proxy_password>@<proxy_ip>:<proxy_port>
   export https_proxy=https://<proxy_username>:<proxy_password>@<proxy_ip>:<proxy_port>
   export no_proxy=localhost,127.0.0.1,127.0.0.2,::1,neteyelocal # (in a cluster:,<cluster_node_ips>)

If the node is part of a cluster, you also need to add the IPs of each node in the cluster, so that the
internal cluster traffic is not sent across the proxy. Be aware that ``no_proxy`` does not support
network masks, so the IPs need to be added individually.

To refresh the current session run :command:`source /etc/profile.d/neteye-proxy.sh` afterwards.

With the configuration mentioned above, when the node is not part of a cluster, the file could look like this:

.. code:: bash

   #!/usr/bin/env bash

   export http_proxy=http://myuser:mypassword@proxy.example.com:12345
   export https_proxy=https://myuser:mypassword@proxy.example.com:12345
   export no_proxy=localhost,127.0.0.1,127.0.0.2,::1,neteyelocal

Configuring Subscription Manager to use the proxy
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

This is an example of how to set the proxy directives in the Subscription Manager configuration.
These commands modify the :command:`/etc/rhsm/rhsm.conf` file.

.. code:: bash

   # subscription-manager config --server.proxy_hostname "proxy.example.com"
   # subscription-manager config --server.proxy_scheme "http"
   # subscription-manager config --server.proxy_port "12345"

The following commands are needed only if the proxy is protected by authentication.

.. code:: bash

   # subscription-manager config --server.proxy_user "myuser"
   # subscription-manager config --server.proxy_password "mypassword"

Configuring DNF
~~~~~~~~~~~~~~~

Configure *DNF* to pass through the proxy. To do this add your proxy settings to the ``[main]``
section of the file :file:`/etc/dnf/dnf.conf`. The resulting file should be similar to the one
below (refer to the `DNF manual <https://dnf.readthedocs.io/en/latest/conf_ref.html>`_ for more
information on the :file:`dnf.conf` options):

.. code:: yaml

  [main]
  gpgcheck=1
  installonly_limit=3
  clean_requirements_on_remove=True
  best=True
  skip_if_unavailable=False
  proxy="http://proxy.example.com:12345"
  proxy_username="myuser"
  proxy_password="mypassword"

.. _nodes_behind_proxy_kubernetes:

Configuring Kubernetes and the |ne| Workloads
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The environment variables described in :ref:`nodes_behind_proxy_configuring_the_environment` do not reach the
Kubernetes cluster that runs |ne|. To make the cluster use the proxy, configure it in the
``neteye.rke2.proxy`` section of :file:`/etc/neteye-environment.yaml`. |ne| then routes through the proxy:

* The container images that RKE2 pulls from the Internet, for example from ``ghcr.io`` and ``quay.io``
* The Helm charts and the operator catalogs that the |ne| installer pulls from the same registries
* The outgoing traffic of the |ne| workloads that run in Kubernetes, such as Keycloak, the OpenTelemetry Collector,
  the EDOT Gateway and the Alyvix RDP access

.. note::

   Leave the ``rke2`` section out when the nodes reach the Internet directly.

Setting Up the Proxy
````````````````````

Add the proxy to :file:`/etc/neteye-environment.yaml`. The URLs must **not** contain credentials, because this file
can be read by every user with access to the node:

.. code-block:: yaml

   neteye:
     rke2:
       proxy:
         http_proxy: "http://proxy.example.com:12345"
         https_proxy: "http://proxy.example.com:12345"
         credentials_file: /root/neteye-proxy-credentials.yaml
         no_proxy:
           - registry.example.com
           - 192.168.0.0/16

``http_proxy``, ``https_proxy``
   The URLs of the proxy, with the ``http`` or ``https`` scheme, a host and optionally a port. Set at least one of them.

``credentials_file``
   The absolute path of the file with the credentials of the proxy. Omit it when the proxy does not require
   authentication.

``no_proxy``
   Additional destinations that must be reached directly: host names, domains, IP addresses and CIDRs. It can be a
   YAML list or a comma-separated string, and it is optional.

You do not need to list the addresses of |ne| itself in ``no_proxy``. The installer always keeps these destinations
off the proxy:

* The loopback addresses, ``.neteyelocal``, ``.svc`` and ``.cluster.local``
* The pod, service and load balancer CIDRs of the cluster
* The external IP addresses and the host names of every node
* On a cluster, also the cluster IP and the network of the internal traffic between the nodes

Storing the Credentials
```````````````````````

If the proxy requires authentication, do not run :command:`neteye install` until you create the file named in
``credentials_file`` as ``root`` and restrict its permissions. Write the user name and the password as they are,
without URL encoding:

.. code-block:: bash

   neteye# umask 077
   neteye# cat > /root/neteye-proxy-credentials.yaml << 'EOF'
   username: myuser
   password: mypassword
   EOF

:command:`neteye install` refuses to continue unless the file is a regular file owned by ``root`` with the mode
``0600`` or ``0400``, and it contains a non-empty ``username``.

.. note::

   |ne| puts the credentials only where the software needs them: in the RKE2 environment file, which is readable only
   by ``root``, and in Kubernetes Secrets. The Kubernetes resources that describe the workloads, such as the Deployments
   and the ``NetEye`` resource, contain no credentials.

.. warning::

   On a **cluster**, :command:`neteye install` reads the credentials file on the node where you run it and, when the
   file is present, copies it to the other nodes with the same owner and mode, so you can run the command from any node.
   It does **not** copy :file:`/etc/neteye-environment.yaml`: edit it on the node from which you run
   :command:`neteye install`, and propagate it to the other nodes with :command:`neteye config cluster sync` so that all
   nodes have the same settings.

Applying the Configuration
``````````````````````````

Install the services that use the proxy:

.. code-block:: bash

   neteye# neteye install --restrict-services-to rke2,neteye-operator-prerequisites,neteye-operator

The command:

* Renders the RKE2 environment file and restarts RKE2, one node at a time, only on the nodes where the proxy
  settings changed. On a single node, the workloads that run in Kubernetes are unavailable for a short time while RKE2
  restarts.
* Reinstalls the OLM controllers with the proxy.
* Writes the proxy to the ``NetEye`` resource, so that the |ne| Operator restarts the workloads with the proxy
  variables and allows their traffic to the proxy in the network policies.

.. note::

   The network policies allow the workloads to reach the **IP addresses** of the proxy. The installer resolves the host
   name of the proxy when it runs. If the IP address of the proxy changes, run the command above again.

The :command:`neteye update` and :command:`neteye upgrade` commands apply the same settings: they render the RKE2
environment file, restart RKE2 one node at a time on the nodes where the proxy settings changed, and update OLM and the
|ne| Operator through the proxy. After you change the section, you therefore do not need to run
:command:`neteye install` before the next update or upgrade.

The |ne| Operator reads the credentials again at its next periodic reconciliation, which happens every ten minutes.
After you change only the user name or the password, run the command above to update each Secret, and expect the
workloads to restart within that time.

.. _nodes_behind_proxy_upgrade_450:

Upgrading from |ne| 4.50
````````````````````````

The upgrade from |ne| 4.50 to 4.51 installs OLM and the |ne| Operator, and the nodes pull their container images from the
Internet. If the nodes reach the Internet only through a proxy, configure it **before** you start the upgrade:

#. On the node from which you run the upgrade, add the ``neteye.rke2.proxy`` section to
   :file:`/etc/neteye-environment.yaml`, as described in `Setting Up the Proxy`_. |ne| 4.50 ignores the section, so you
   can add it at any time before the upgrade.
#. If the proxy requires authentication, create the credentials file, as described in `Storing the Credentials`_.
#. On a cluster, propagate :file:`/etc/neteye-environment.yaml` to the other nodes with
   :command:`neteye config cluster sync`.

You do not need to run :command:`neteye install`: the upgrade renders the RKE2 environment file, restarts RKE2 one node
at a time on the nodes where it changed, and installs OLM and the |ne| Operator through the proxy.

Verifying the Configuration
```````````````````````````

Check that the proxy is part of the ``NetEye`` resource, without its credentials, and that the operator created the
Secret with the proxy variables in the namespaces of the workloads:

.. code-block:: bash

   neteye# kubectl get neteye neteye -n neteye-tenant-shared -o jsonpath='{.spec.proxy}'
   neteye# kubectl get secret -A | grep -E 'neteye-proxy|olmv1-proxy'

The ``neteye-proxy-credentials`` Secret in the ``neteye-tenant-shared`` namespace holds the credentials, the
``olmv1-proxy`` Secret in the ``olmv1-system`` namespace holds the proxy variables of the OLM controllers, and each
namespace with |ne| workloads has a ``neteye-proxy`` Secret.

Removing the Proxy
``````````````````

Delete the ``neteye.rke2.proxy`` section from :file:`/etc/neteye-environment.yaml`, synchronize the file on a cluster,
and run :command:`neteye install --restrict-services-to rke2,neteye-operator-prerequisites,neteye-operator` again.
The proxy is removed from RKE2, from the OLM controllers and from the |ne| workloads, and the Secrets that held it are
deleted. You can delete the credentials file afterwards.

Configuring Kibana
~~~~~~~~~~~~~~~~~~

If you have installed the :ref:`Elastic Stack module <elastic-stack>`, your proxy configuration must be
provided to the Kibana service for it to reach the :code:`epr.elastic.co` repository in order to handle the integration of the Elastic Agents.
To accomplish this, you can append the following line to the Kibana service configuration file at
:file:`/neteye/local/kibana/conf/kibana_user_customization.yml`:

.. code:: yaml

  xpack.fleet.registryProxyUrl: "<protocol>://<proxy_username>:<proxy_password>@<proxy_ip>:<proxy_port>"

.. note::

   If you are in a cluster environment, please apply this change on each `kibana` node.

After making this change, if your Kibana instance was already configured you must restart the service in order to apply
the new settings as shown below; otherwise this operation will be taken care of by the :command:`neteye install`
command.

.. code:: bash

   # systemctl restart kibana

Configuring Elasticsearch plugins
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

If you need to install additional Elasticsearch plugins via the :command:`elasticsearch-plugin` utility, or
if you already installed them, you must configure the proxy settings in the Elasticsearch configuration.
To do so, you need to add the following lines to the file :file:`/etc/profile.d/neteye-proxy.sh`:

.. code:: bash

   export CLI_JAVA_OPTS="-Djava.net.useSystemProxies=true"


Alternatively, you can configure specific proxy settings for Elasticsearch by adding the following lines to the
:file:`/etc/profile.d/neteye-proxy.sh` file:

.. code:: bash

   export CLI_JAVA_OPTS="-Dhttp.proxyHost=<proxy_ip> -Dhttp.proxyPort=<proxy_port> -Dhttps.proxyHost=<proxy_ip> -Dhttps.proxyPort=<proxy_port>"


You can find more information about available options in the `Elasticsearch documentation
<https://www.elastic.co/guide/en/elasticsearch/plugins/current/_other_command_line_parameters.html#_proxy_settings>`_.

.. warning::

   Due to a limitation in the Elasticsearch plugin manager, it is not possible to configure an authenticated proxy for
   the plugin installation process. If you are behind a proxy that requires authentication, you are required to either
   configure your http proxy to allow the Elasticsearch nodes to reach the Internet without authentication, or
   manually download the plugin and install it. Note that, if you choose the latter option, you will need to manually
   uninstall it during the :command:`neteye update` or :command:`neteye upgrade` process and reinstall it
   afterwards.
