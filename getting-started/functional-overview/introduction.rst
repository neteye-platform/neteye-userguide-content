

Introduction to NetEye
======================

Welcome to the |ne| product documentation.

The structure of this user guide follows that of the various modules
provided in the |ne| distribution, and contains both conceptual and
practical information on how to use the |ne| system for many purposes
you'll find in the Introduction.

.. _product-overview:

Product Overview
----------------

.. include:: introduction/product-overview.inc.rst

.. _neteye-intended-use:

Intended Use
------------

.. Annex II §4

|ne| is a platform designed to perform a wide range of monitoring
activities by means of the software natively developed by the |ne|
team, or software integrated with the system.
A set of modules available within |ne| provides a full spectrum
of monitoring services, depending on your business needs.

Below, you will find a list of |ne|'s core functionalities grouped in
categories, which will help you construct your monitoring solution with |ne|
based on your needs.

You can learn more about the capabilities of |ne| in dedicated chapters of
|ne|'s Functional Overview below.

.. _neteye-security-environment:

Security Environment
--------------------

.. Annex II §4

|ne| is intended to run securely only within the environment described below.
Operating it outside of these conditions is not covered by its intended use;
see :ref:`neteye-cra-security-risk-information`.

* **Platform**: |ne| is based on :ref:`Red Hat Enterprise Linux 8 <rhel-os>`
  and runs on a :ref:`physical server or virtual machine <neteye-single-requirements>`
  (VMware, KVM or Hyper-V). A cluster can also be installed on
  :ref:`Microsoft Azure <howto-azure-installation>` or
  :ref:`AWS <howto-aws-installation>`. All the conditions in this section
  apply equally to these installations. For further information, see
  :ref:`Underlying Operating System <rhel-os>` and
  :ref:`Requirements for a Node <neteye-single-requirements>`.
* **Deployment**: |ne| runs as a
  :ref:`single node, cluster, or master with satellites <neteye-architecture-intro>`.
* **Network placement**: |ne| must not be directly reachable from the
  Internet. Access from outside the trusted network must be restricted through
  a VPN, a :ref:`reverse proxy <howto-networking-proxy>` that filters incoming
  traffic, or firewall rules.
* **Outgoing connections**: each node needs
  :ref:`access to the update and license services <neteye-single-requirements>`,
  directly or through a proxy.
* **Supported release**: only a
  :ref:`release that continues to receive security fixes <bugfix-policy>` must be
  operated.
* **Hardening**: change the default password of the ``root`` operating system
  user to a strong one; |ne| requires this at the
  :ref:`first login via terminal or SSH <neteye-initial-conf>`. Replace the
  :ref:`self-signed certificate <neteye-https-conf>` that is generated during
  installation with a trusted one.

.. _neteye-security-properties:

Security Properties
-------------------

.. Annex II §4

|ne| provides the following security functions, each linked to the section of
this guide that describes it.

* **Identity and access management**: users are authenticated by
  :ref:`Keycloak <roles-users-permissions>`, and their permissions are
  defined by :ref:`roles <auth-roles>` managed in Icinga Web 2.
* **Audit trail**: the creation, modification, deletion and deployment of
  objects in the modules integrated with the Audit Log are
  :ref:`recorded and can be reviewed <auditlog-introduction>`, together with
  the user who made the change and the time it was made.
* **Encryption in transit**: the |ne| interfaces use TLS, for example
  :ref:`HTTPS for the web interface <neteye-https-conf>`.
* **Security updates**: security fixes are delivered through
  :ref:`updates <update-procedure>`.
* **Verification of the ISO image**: the installation image should be
  :ref:`verified with its GPG signature and SHA-256 checksum <acquire-iso>`.
* **Backup and recovery**: configurations and data can be
  :ref:`backed up and restored <backup-restore>`.
* **Vulnerability reporting**: security issues should be
  :ref:`reported to the security team <report-vulnerability>`.

.. _intro-neteye-releases:

Releases and Latest News
------------------------

.. include:: introduction/releases-news.inc.rst

|ne| Core & Components
----------------------

All the functionality provided by |ne| is delivered to the user
within |ne| Modules.

The Modules that are shipped with the standard |ne| image constitute the
**NetEye Core**. All other Modules are called **NetEye Components**
and can be installed on demand. More information can be
found in the section :ref:`neteye-components`.


.. include:: introduction/neteye-core.inc.rst

.. include:: introduction/feature-modules.inc.rst

Support
-------
.. include:: introduction/support.inc.rst
