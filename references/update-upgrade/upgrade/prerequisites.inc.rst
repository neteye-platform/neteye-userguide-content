Before starting the upgrade, carefully read the latest release notes on `NetEye's blog <https://www.neteye-blog.com/blog/category/release-notes-2/>`_ and check the features that will change or be deprecated.

#. All NetEye packages installed on a currently running version must be updated according to the
   :ref:`update procedure <update-procedure>` prior to running the upgrade.

#. NetEye must be up and running in a healthy state.

#. .. include:: /references/update-upgrade/update/free-disk-space.inc.rst

#. .. include:: /references/update-upgrade/update/elastic-prerequisites.inc.rst

#. |ne| services are progressively moving to Kubernetes to improve
   scalability, security, resource management and the speed of updates.

   Access to the following domains is strictly required for upgrading to |ne| 4.51: Please ensure that all |ne| nodes
   can reach these domains over HTTPS (TCP port 443):


     .. csv-table::
        :header: "Domain", "Port", "Intended Use"
        :widths: 25, 15, 60

        "ghcr.io", "443 TCP", "GitHub container images"
        "api.github.com", "443 TCP", "GitHub container images"
        "pkg-containers.githubusercontent.com", "443 TCP", "GitHub container images"
        "quay.io", "443 TCP", "Quay container images"
        "cdn01.quay.io", "443 TCP", "Quay container images"
        "docker.io", "443 TCP", "Docker Hub container images"
        "hub.docker.com", "443 TCP", "Docker Hub container images"
        "auth.docker.io", "443 TCP", "Docker Hub container images"
        "index.docker.io", "443 TCP", "Docker Hub container images"
        "registry-1.docker.io", "443 TCP", "Docker Hub container images"
        "production.cloudfront.docker.com", "443 TCP", "Docker Hub container images"
        "\*.cloudflarestorage.com", "443 TCP", "Container images"
        "rpm.rancher.io", "443 TCP", "Rancher packages"
        "docker.elastic.co", "443 TCP", "Elastic container images (only with the Elastic Stack)"
        "docker-auth.elastic.co", "443 TCP", "Elastic container images (only with the Elastic Stack)"

   If the nodes reach the Internet only through a proxy, configure the proxy of the Kubernetes cluster **before** you
   start the upgrade, because the upgrade installs OLM and the |ne| Operator and pulls their container images. |ne| 4.50
   ignores this configuration, so you can add it at any time before the upgrade:

   #. On the node from which you run the upgrade, add the ``neteye.rke2.proxy`` section to
      :file:`/etc/neteye-environment.yaml`, as described in :ref:`nodes_behind_proxy_kubernetes`.
   #. If the proxy requires authentication, create the credentials file described in the same section.
   #. On a cluster, propagate :file:`/etc/neteye-environment.yaml` to the other nodes with
      :command:`neteye config cluster sync`.

   You do not need to run :command:`neteye install`: the upgrade renders the RKE2 environment file, restarts RKE2 one
   node at a time on the nodes where it changed, and installs OLM and the |ne| Operator through the proxy.
