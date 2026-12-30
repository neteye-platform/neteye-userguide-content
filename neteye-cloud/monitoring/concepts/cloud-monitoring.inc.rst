.. _cloud-monitoring:

Monitoring with |nec|
~~~~~~~~~~~~~~~~~~~~~

|nec| Monitoring is a fully-managed cloud monitoring solution. Designed to
provide continuous visibility and protection, the service is delivered and
operated entirely in the cloud, ensuring reliability, scalability, and reduced
operational overhead for the end-users.

Unlike traditional monitoring systems, |nec| Monitoring requires no complex
setup or day-to-day management on your side. Our Network Operations Center (NOC)
and Security Operations Center (SOC) support teams (see |support|) handle all
aspects of monitoring, alerting, and response, so you can focus on your core
business activities.

This user guide will help you understand how the service operates, how to
interpret the dashboards you see and notifications you receive, and how to
collaborate effectively with the operations teams to maximize the value of the
monitoring solution.

.. rubric:: Topic Areas Covered under Monitoring

- **Network Monitoring**: Monitors ports (dropped packets, errors), throughput
  (traffic, bandwidth), latency, and hardware devices.
- **System & Storage Monitoring**: Monitors hardware (hosts), operating systems,
  processes, system services (DNS, DHCP, Active Directory), and processes.
  Tracks system performance (CPU, RAM, disk) and stores relevant data.
- **Application Monitoring**: Monitors the availability and performance of
  applications, including web servers, databases, Outlook, etc.
- **Events**: Collects events from various sources (SNMP traps,
  email, logs, SMS) and, based on logical conditions, triggers actions such as
  service status updates, notifications, or forwarding to the
  :ref:`Tornado event processor <tornado-architecture>`.
- **Service Level Management**: Ensures IT service compliance with predefined
  SLAs using collected data. Includes SLA definition, monitoring, reporting,
  and optimization (available as a |nec| Evolutionary Activity - AEV).
- **Business Services**: Maps relationships between IT components and aggregates
  them into business services. Monitors availability, serving as the basis for
  SLA monitoring (available as AEV).

.. rubric:: |nec|'s Tools for Monitoring Those Elements

- **Monitoring Environment**: Provides a comprehensive overview of the monitored
  environment, including hosts, services, and their status. Offers detailed
  insights into the health and performance of each monitored component.
- **Views and Dashboards**: Offers customizable dashboards that display
  real-time data, allowing you to immediately see graphs that focus on specific
  metrics or components of interest.
- **Notifications**: Configurable alerts and notifications that inform users of
  critical events or changes in the monitored environment, either displayed
  onscreen or sent via communication channels like email and SMS.
- **Downtime Management**: Allows users to schedule and manage downtimes for
  maintenance or other planned activities. Ensures that alerts are suppressed
  during these periods to avoid unnecessary notifications.
- **Business Process Monitoring**: Monitors the performance and availability of
  :ref:`business processes <cloud-business-monitoring>`, providing insights into
  how IT services impact business operations such as identifying bottlenecks.
- **Performance Data Analysis**: Collects and analyzes performance data over
  time, enabling users to identify trends, forecast future performance, and
  make informed decisions about capacity planning and resource allocation.
- **Autodiscovery**: Automatically detects and maps network devices, hosts, and
  services, simplifying the initial setup and ongoing management of the
  monitoring environment. Imports them into the monitoring environment with
  a basic configuration.
