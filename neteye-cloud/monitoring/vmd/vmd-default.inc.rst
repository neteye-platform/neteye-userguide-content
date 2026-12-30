
VMD
~~~

To easily and reliably check the status of a Monitored Object it is fundamental
to find all its Monitoring information in a single point. |nec|'s VMD module
integrates the information related to your virtualization infrastructure next
to each host in the monitoring view.

vSphereDB Monitoring Integration is available by default for all |nec|
Monitoring Service subscribers.

During the onboarding process, you provide the necessary information and
parameters needed to configure VMD for your environment (such as vCenter
details, and Monitoring backend identifiers like Icinga DB Resource and Source
Type). Based on this a mapping will be created for each monitored host to a
corresponding VMD Object — host or virtual machine.

After the mapping has been performed, you will be able to see a section in the
status page of those monitored hosts mapped to a VMD Object.


.. figure:: /core-modules/director/img/vspheredb-monitoring-integration.png
   :alt: vSphereDB Monitoring Integration

   vSphereDB Monitoring Integration Section.


vSphereDB Dashboards
````````````````````

The |nec| VMD installs out-of-the-box dashboards in :ref:`itoa-module-description`,
which give you easy access to both an overview and detailed information of your
virtualization infrastructure.

In particular, the dashboards are available in the **Main Org.** Grafana
Organization under the folder ``neteye-vspheredb-graphs`` and include the
following dashboards:

* **Top VMs**: Shows you which Virtual Machines are responsible for the most
  traffic on their Virtual Interfaces in the given time period
* **Virtual Machine Details**: Gives you insights into the system-level
  performance of each Virtual Machine
