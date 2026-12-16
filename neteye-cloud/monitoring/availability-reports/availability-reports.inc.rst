.. _nec-monitoring-availability-reports:

Availability Reports
~~~~~~~~~~~~~~~~~~~~

Besides monitoring the current state of your hosts and services, |nec| can
also measure how available they have been over time and whether they met the
availability levels you expect. These measurements are delivered to you as
**availability reports**, based on Service Level Agreements (SLA) and Service
Level Management (SLM).

The |nec| Support team configures and schedules availability reports on your
behalf, and the reports are delivered to you by email on a regular basis.

Availability reports cover:

* **SLA reports**: Availability of hosts or services, either individually or
  collectively, compared against a threshold. These reports are based on the
  monitoring data collected by |nec|.
* **SLM reports**: Availability of hosts or services within the operational
  time you define, compared against a threshold. These reports are based on
  Service Level Management concepts such as SLA types and availability
  contracts.

To learn more about how availability is measured and reported, see
:doc:`/getting-started/functional-overview/slm-and-reporting`.

.. note:: The reporting functionality is not available in the |nec| interface
   you have access to, so all reports are managed through the |nec| Support
   team. Only scheduled SLA and SLM reports can be requested. Resource
   reports are not available through this process.


Requesting and Managing Availability Reports
````````````````````````````````````````````

All requests related to availability reports are handled through the
|nec| `Support Portal
<https://siwuerthphoenix.atlassian.net/servicedesk/customer/portal/13>`_
by opening a **Configuration Help** request. You can use it to:

* Request a new scheduled report
* Edit an existing report, for example, to change the objects it includes,
  its timeframe, or its threshold
* Change the scheduling of a report, its format, or its recipients
* Delete the scheduling of a report, so that it is no longer sent
* Add, change, or remove the monitored objects a report is based on

When you request a new report, include the information described in the
sections below. When you request a change to an existing report, specify the
report name and the values you want to change.


Information to Include in Your Request
``````````````````````````````````````

For either an SLA or SLM report, provide:

* **Name**: Name of the report. Use this name as the reference in all future
  requests about the report, for example, when you ask to edit it, change
  its scheduling, or delete it.
* **Description**: A brief description of what the report should show and why
  you need it. This helps the |nec| Support team understand your goal and
  verify that the other values match it.
* **Objects to include**: How to identify the objects to include in the
  report, for example, a list of host groups, a list of hosts, or a custom
  variable and its allowed values.
* **Timeframe**: Time window over which the availability of each object is
  checked, for example, from a given date to another, the last X days, or the
  last month.
* **Calculation period**: Unit of time into which the timeframe is divided in order to
  calculate the availability, for example, daily, weekly, or monthly. See
  :term:`Calculation Period`.
* **Threshold**: Expected availability level of each object, as a percentage
  from 0.0 to 100.0.
* **Format**: One or more output formats: PDF, JSON, CSV.
* **Recipients**: List of email addresses that should receive the report.
* **Frequency**: How often the report should be generated and sent, and on
  which day of the week or of the month, for example, every Monday or on the
  first day of each month.

For an **SLA report**, also provide:

* **Report type**: Type of objects and the kind of SLA report: *Host SLA*,
  *Total Host SLA*, *Service SLA*, or *Total Service SLA*. *Host SLA* and
  *Service SLA* reports show the availability of each included object, while
  the *Total* variants show the overall availability of all included objects.

For an **SLM report**, also provide:

* **Included objects type**: Type of objects to include in the report, that
  is, hosts or services.
* **Operational time**: Time window during which the included objects are
  expected to provide their services to end users, for example, business
  hours or 24x7. See :term:`Operational Time`.
