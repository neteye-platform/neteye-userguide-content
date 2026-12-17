Integration with Elasticsearch
------------------------------

Icinga comes with a list of pre-configured modules to get started. These include the basic features
for Icinga to function, like the `api`, `checker`, `mainlog` and `notification`. Furthermore we
also ship some activated features, in specific the `livestatus`, `influxdb` and `icingadb`.
As a special feature that will only be pre-configured, but not automatically enabled,
we have the `neteye_otlpmetricswriter`.


.. _icinga2-features-otlpmetricswriter:

|ne| OTLPMetrics Writer
++++++++++++++++++++++++

The `neteye_otlpmetricswriter` feature comes pre-configured with the `elastic-stack` module and
provides the recommended way to send Icinga 2 performance data to Elasticsearch through the
NetEye OpenTelemetry pipeline.

This feature configures the upstream `OTLP Metrics Writer <https://icinga.com/docs/icinga-2/snapshot/doc/14-features/#otlpmetrics-writer>`_
so that metric payloads are forwarded to the NetEye :ref:`cross-tenant-otel-collector` and then
stored in Elasticsearch datastreams.

Once activated, the writer publishes check performance data to datastreams named in the format
``metrics-icinga2.otel-<neteye_tenant>``. These datastreams use the component template
``metrics-otel@custom``, which allows additional optimizations such as lifecycle management.

To enable the feature, run the following command on the node that owns ``icinga2-master``:

.. code:: neteye-console

  master# icinga2-master feature enable neteye_otlpmetricswriter

Then restart the ``icinga2-master`` service:

-  Single node:

   .. code:: neteye-console

     neteye# systemctl restart icinga2-master

-  Cluster environment:

   .. code:: neteye-console

     cluster# pcs resource restart icinga2-master

.. note::
  You might want to disable the `influxdb` feature if you have enabled the `neteye_datastreamwriter` feature,
  as otherwise you are having the performance data duplicated, wasting disk space.

Migrate from the DatastreamWriter
"""""""""""""""""""""""""""""""""

If you migrate from the `neteye_datastreamwriter` feature to the `neteye_otlpmetricswriter` feature,
disable the `neteye_datastreamwriter` feature and remove the Elasticsearch index template
``icinga2-metrics``:

#. On the node that owns ``icinga2-master``, disable the `neteye_datastreamwriter` feature:

   .. code:: neteye-console

     master# icinga2-master feature disable neteye_datastreamwriter

#. Restart the ``icinga2-master`` service:

   -  Single node:

      .. code:: neteye-console

        neteye# systemctl restart icinga2-master

   -  Cluster environment:

      .. code:: neteye-console

        cluster# pcs resource restart icinga2-master

#. Remove the Elasticsearch index template ``icinga2-metrics``:

   .. code:: neteye-console

     neteye# /usr/share/neteye/elasticsearch/scripts/es_curl.sh -X DELETE "https://elasticsearch.neteyelocal:9200/_index_template/icinga2-metrics"


|ne| DatastreamWriter
+++++++++++++++++++++

.. warning::
  The `neteye_datastreamwriter` feature is deprecated and will be removed in a future release.
  Use :ref:`icinga2-features-otlpmetricswriter` instead.

The `neteye_datastreamwriter` feature comes pre-configured with the `elastic-stack` module and was
used as an alternative data sink for the `influxdb` writer to send metric data to Elasticsearch.
The feature ships the required Elasticsearch permissions and configures the writer with the
appropriate client certificate credentials.

Once activated, the feature will write the performance data of all checks out to Elasticsearch
Datastreams. Each Datastream has a name in the format `metrics-icinga2.<check>-<neteye_tenant>`
which includes the component template `metrics-icinga2@custom` for further optimizations, such as
setting a lifecycle policy.

The writer also allows you to further customize the behavior, like adding custom tags and labels or
filtering events out before sending them to Elasticsearch. To add additional information, please
take a look at the config file. :file:`/neteye/shared/icinga2/conf/icinga2/features-available/neteye_datastreamwriter.conf`
Every available option that's open to you is documented there until the feature with the official
documentation is released to the general public by Icinga2

..
  ToDo: Link to the documentation of icinga2 once the feature has been released.

To enable the feature, run the following command on the node that owns ``icinga2-master``:

.. code:: neteye-console

  master# icinga2-master feature enable neteye_datastreamwriter

Then restart the ``icinga2-master`` service:

-  Single node:

   .. code:: neteye-console

     neteye# systemctl restart icinga2-master

-  Cluster environment:

   .. code:: neteye-console

     cluster# pcs resource restart icinga2-master


.. note::
  You might want to disable the `influxdb` feature if you have enabled the `neteye_datastreamwriter` feature,
  as otherwise you are having the performance data duplicated, wasting disk space.
