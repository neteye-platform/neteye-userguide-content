Organizing with Groups
~~~~~~~~~~~~~~~~~~~~~~

Although you can inherit the properties of your hosts and services from
Host Templates and Service Templates, that's only one possible way to
distinguish them.

Hostgroups and Servicegroups can be created by making a request to |support|,
and you can then view them within the **Overview** section in the left side
menu. This view lists hosts and service states in aggregation, as shown here:

.. _figure-nec-host-service-groups:

.. figure:: /neteye-cloud/monitoring/img/host_and_service_groups.png
   :alt: Viewing hostgroups and servicegroups

   Viewing host groups and service groups

Groups are created either by assigning hosts and services to them via a query,
or by adding a named ``tag`` that is used as the inclusion criteria in an
existing group.  You cannot, however, nest one group within another group.

Groups can also be used like tags are, which can be useful for RBAC,
Notification management and so on.
