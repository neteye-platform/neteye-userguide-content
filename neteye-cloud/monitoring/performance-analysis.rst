.. _nec-performance-analysis-section:

Performance Analysis and ITOA
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

IT Operations Analytics (ITOA) supports users in the active exploration of
operational data from systems, applications, and networks. In |nec|, the ITOA
module presents this data in interactive graphs and dashboards, helping you
investigate performance bottlenecks, spot trends, and plan future capacity
improvements. For more on the analytics components in |ne| and how they fit
together, see the :ref:`ITOA module overview <itoa-module-description>`.

In order to produce the interactive graphs shown in ITOA dashboards, |nec|
collects performance measurements -- such as response times and CPU usage --
from monitoring checks and, where configured, from agents and other sources.
These measurements are stored over time, allowing you to examine historical
behavior rather than just the current status. You can select a time range and
drill down into the metrics for hosts and services, either by themselves or
synchronized with other hosts and services, to understand what changed and when.

.. include:: performance-analysis/performance-analysis.inc.rst
