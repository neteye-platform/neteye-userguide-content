.. _nec-accessing-historical-performance-data:

Accessing Historical Performance Data
`````````````````````````````````````

To understand how a monitored host or service has changed recently, open its
Details panel and review its :ref:`Performance Graphs <fig-itoa-dashboard>`
(Scripted Dashboards) for a quick view of recent measurements. These graphs
load immediately, collect and display data without further configuration, and
provide a high-level overview of the data, but they are limited to a few
pre-defined metrics and a short time range, and they are not interactive.

.. figure:: /neteye-cloud/monitoring/img/scripted-dashboard-example.png
   :alt: A Scripted Dashboard for a monitored object

   A Scripted Dashboard for a monitored object

To show a longer period of time or get a more detailed comparison where you can
drill down to the time ranges you're interested in, go to the left side ITOA
menu where you will find the Grafana interactive :ref:`analytics dashboards <itoa-dashboards-item>`
with data visualizations like this:

.. figure:: /neteye-cloud/monitoring/img/grafana-dashboard-example.png
   :alt: An interactive Grafana dashboard for a monitored metric

   An interactive Grafana dashboard for a monitored metric

A Grafana dashboard brings related measurements together in *panels*, each
with its own data query and visualization. For example, a *Host Performance*
dashboard can show CPU usage and service response times side by side, helping
you investigate whether increased resource usage coincided with slower
responses.

You can change the filters for what the dashboard shows without having to
change the underlying database query each time. Just use the row of dropdowns
above the graph: as you select a new value, the query will automatically be
updated.  For instance to change the host, just click on the ``Host`` dropdown
immediately above the graph and choose a new one.

You can also set a specific time range to cover the period you want to
investigate using the chart's time controls (above the row of dropdowns) to
narrow the interval and compare measurements before and after an event, such as
a rise in response time or resource usage. You can also copy a panel to the
same dashboard and make simple changes, in order to highlight the differences.

.. note:: Historical charts show only performance data that was collected and
   is still available in storage. If you don't see measurements you expected to
   see, check that the host or service was monitored at the time, and that your
   account has access to the dashboard.


.. _nec-building-grafana-dashboard:

Building a Grafana Dashboard
````````````````````````````

Before you begin, choose a host whose checks already collect the measurements
you want to display. Your account needs dashboard-editing access in the
appropriate Grafana organization, normally the **Editor** or **Admin** role,
and permission to save dashboards in the chosen folder. If the **ITOA** menu
or editing controls are unavailable, ask your administrator to check your
:ref:`access permissions <itoa-user-permissions-conf>`.

To create a new Grafana Dashboard:

#. In the left side |nec| sidebar, select **ITOA** to open the integrated
   Grafana interface. If you can access multiple organizations, switch to the
   organization associated with the tenant whose data you want to analyze.
   Dashboards and data sources belong to an organization; selecting the wrong
   one can hide the data you need.

#. Open **Dashboards**, then select **New > New Dashboard**. Click
   **+ Add visualization** and choose an existing data source containing
   the host's performance measurements. Use the source configured for your
   environment rather than assuming that the default source contains your
   metrics. For details about available sources and their query editors, see
   :ref:`ITOA data sources <itoa-datasources>`. If the required source is
   missing, ask your administrator to configure it.

   .. figure:: /neteye-cloud/monitoring/img/build-new-grafana-dashboard.png
      :alt: The New Dashboard panel

      Creating a new Grafana dashboard

#. In the panel editor's **Queries** tab, build a query for CPU usage on the
   selected host. The editor and query language depend on the data source.
   For an InfluxDB source, for example, select the measurement and field that
   contain CPU usage, and filter by the host and service tags where present.
   Use the actual names in your data source, not the dashboard's display
   labels, and ensure that the query uses the dashboard's selected time range.

   .. Need a higher resolution version of this image

   .. figure:: /neteye-cloud/monitoring/img/build-grafana-query.png
      :alt: The panel editor's Queries tab

      Creating a query that will bring data into the new panel

   Select a period when the check was collecting data and click **Refresh**
   to preview the results. If no data appears, check the selected source,
   metric, filters, and time range before continuing.

#. Choose the **Time series** visualization. Under **Panel options**, give
   the panel a descriptive title such as **CPU Usage**. Under **Standard
   options**, select a unit matching the stored values: for CPU percentages,
   distinguish between values on a 0-100 scale and fractions on a 0-1 scale.
   Use the legend to identify the displayed series. See the
   :ref:`panel overview <itoa-panels>` for more about panel queries and
   visualizations.

#. Click **Back to dashboard**. You can add another panel by selecting
   **Add > Visualization** in the dashboard header and repeating the query and
   visualization steps, for instance by choosing other metrics on the same host.
   Multiple panels will allow you to compare different measurements side by
   side. Select the correct time unit for the stored values and then return to
   the dashboard to arrange or resize the panels so that you can compare them.

   Grafana provides a wide variety of visualization panel types, and you can
   arrange them at any time by dragging and dropping or resizing:

   .. figure:: /neteye-cloud/monitoring/img/grafana-panel-types.png
      :alt: Example panel types in a Grafana dashboard

      Example panel types within a Grafana dashboard

#. Click **Save dashboard**, enter a title such as **Host Performance**, and
   select a folder your intended audience can access. Add a description
   identifying the host and purpose of the dashboard, then click **Save**.
   Click **Exit edit** when you have finished.

#. Now reopen the saved dashboard from **Dashboards**. Use the time picker to
   select a relative interval, such as the last 24 hours, or an absolute
   interval around an incident. Check that all the panels you created show
   measurements for the intended host and period, and that narrowing the time
   range in one panel also narrows the others.

Saving a dashboard in Grafana does not automatically add it to a monitored
object's **Performance Graph**. To make it available there, an administrator
can configure a :ref:`mapping to a service or checkcommand
<grafana-performance-mapping>`.


.. _nec-drilling-into-metrics:

Drilling Into Metrics with Queries
``````````````````````````````````

Open **ITOA** in the |nec| sidebar, then find **Host Performance** under
Grafana's **Dashboards**. Each panel displays the results of its saved query.
You can inspect these results and change the displayed period without editing
the dashboard or its queries.

Let's start with the **CPU Usage** graph. Use the dashboard time picker to
select a broad interval, such as **Last 24 hours**, and look for peaks or
sustained increases. For an older incident, enter its date and times in the
**From** and **To** fields and click **Apply time range**. Check the displayed
time zone before comparing the graph with an incident timestamp. Hover over the
graph to read a measurement's time and value, and use the legend to focus on
the relevant series.

To investigate a peak more closely, click and drag horizontally across the
graph to select the interval around it. Grafana narrows the dashboard time
range and refreshes panels that follow that range. Include some time before
and after the peak so that you can see the baseline and recovery periods. Use
the **Zoom out** control or the time picker to return to a broader view;
zooming does not change the saved query definitions.

To drill down into two graphs simultaneously, keep two measurement panels
visible on the same dashboard. Confirm that both queries select the intended
host and follow the dashboard's time range. Use the same displayed time zone
and avoid panel-specific time shifts or query filters that select a different
period. If necessary, ask a dashboard editor to correct these settings and
arrange the panels so their time axes are easy to compare.

For synchronized inspection, you can select **Edit > Settings**, open
the **General** tab, and set the graph tooltip behavior under **Panel options**
to **Shared tooltip**. This displays a crosshair and tooltips across graph
panels when you hover over one of them. **Shared crosshair** instead shares
only the time marker. Save the dashboard and exit edit mode before continuing.

.. note:: If you have view-only access, ask the dashboard owner to enable
   this setting.

For example, suppose a service became slow at time 14:05. Select an absolute
interval, such as the surrounding period 14:00 to 14:15 on the incident date.
You might see CPU usage rise from 25% to 95% while response time increases
from 100 ms to 800 ms. Drag over the interval around 14:05 in either graph to
zoom both together, then move the pointer along one graph: the shared marker
lets you inspect the other panel at the corresponding time. Compare when each
increase begins and whether both return to normal about the same time.

Treat simultaneous changes as a clue, not certain proof that one caused the
other. For instance, check whether response times rose before or after CPU
usage, and compare the same period with |nec|'s monitoring history or other
available evidence. Measurements may have different collection intervals, and
query aggregation can smooth short spikes. Try inspecting tooltip timestamps
rather than assuming every displayed point represents an identical sampling
instant. Zooming cannot reveal measurements that were never collected.
