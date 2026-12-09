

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

* **Platform**: |ne| is based on Red Hat Enterprise Linux 8 and runs on a
  physical server or on a virtual machine on VMware, KVM or Hyper-V. A
  cluster can also be installed on Microsoft Azure or AWS, see
  :ref:`Azure <howto-azure-installation>` and :ref:`AWS <howto-aws-installation>`.
  All the conditions in this section apply equally to these installations.
  See :ref:`Underlying Operating System <rhel-os>` and
  :ref:`Requirements for a Node <neteye-single-requirements>`.
* **Deployment**: |ne| runs as a single node, as a cluster, or as a master
  with satellites. See :doc:`Architecture </getting-started/architecture/intro>`.
* **Network placement**: |ne| must not be directly reachable from the
  Internet. Access from outside the trusted network must go through a VPN,
  a :ref:`reverse proxy <howto-networking-proxy>` or a network restriction.
* **Outgoing connections**: each node needs access to the update and license
  services, directly or through a proxy. See
  :ref:`Requirements for a Node <neteye-single-requirements>`.
* **Supported release**: only a release that still receives security fixes
  must be operated. See the :ref:`Bugfix Policy <bugfix-policy>`.
* **Hardening**: replace the self-signed certificate that is generated during
  installation with a trusted one. See
  :ref:`HTTPS Configuration <neteye-https-conf>` and
  :ref:`Known Risks and Foreseeable Misuse <neteye-cra-security-risk-information>`.

.. _neteye-security-properties:

Security Properties
-------------------

.. Annex II §4

|ne| provides the following security functions, each described in the
linked section of this guide.

* **Identity and access management**: users, authentication and roles are managed by
  Keycloak. See :ref:`Identity and Access Management <roles-users-permissions>`.
* **Audit trail**: changes made to |ne| are recorded and can be reviewed. See
  :ref:`Audit Log <auditlog-introduction>`.
* **Encryption in transit**: the |ne| interfaces use HTTPS. See
  :ref:`HTTPS Configuration <neteye-https-conf>`.
* **Security updates**: security fixes are delivered through updates. See the
  :ref:`Update Procedure <update-procedure>`.
* **Verification of the ISO image**: the installation image can be verified
  with its GPG signature and SHA-256 checksum. See
  :ref:`Acquiring NetEye ISO Image <acquire-iso>`.
* **Backup and recovery**: configuration and data can be backed up and
  restored. See :ref:`Backup and Restore <backup-restore>`.
* **Vulnerability reporting**: security issues can be reported to the security
  team. See :ref:`Reporting Vulnerabilities <report-vulnerability>`.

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
