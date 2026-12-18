Elastic Stack Upgrade to v9.6
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

In |ne| 4.52, Elastic Stack is upgraded from version 9.5 to 9.6. To ensure
compatibility, review the official breaking changes linked below:

* `Elasticsearch <https://www.elastic.co/docs/release-notes/elasticsearch/breaking-changes#elasticsearch-9.6.0-breaking-changes>`_

* `Kibana <https://www.elastic.co/docs/release-notes/kibana/breaking-changes#kibana-9.6.0-breaking-changes>`_

* `Elastic Agent <https://www.elastic.co/docs/release-notes/elastic-agent/breaking-changes#elastic-agent-9.6.0-breaking-changes>`_

* `Beats <https://www.elastic.co/docs/release-notes/beats/breaking-changes#beats-9.6.0-breaking-changes>`_

* `Elastic Observability <https://www.elastic.co/docs/release-notes/observability/breaking-changes#elastic-observability-9.6.0-breaking-changes>`_

* `Elastic Security <https://www.elastic.co/docs/release-notes/security/breaking-changes#elastic-security-960-breaking-changes>`_


Telegraf Upgrade to v1.41
~~~~~~~~~~~~~~~~~~~~~~~~~

In |ne| 4.52, we are upgrading Telegraf from version 1.38 to 1.41. Please review
the following changes before upgrading, especially if you maintain custom
Telegraf configurations:

* **Processors and aggregators:** the ``skip_processors_after_aggregators``
  agent setting now defaults to ``true``, so processors no longer run a second
  time on metrics emitted by aggregators. If you rely on the old behavior, set
  ``skip_processors_after_aggregators = false`` explicitly.

* **Configuration file locations:** the default configuration locations are
  now used only when neither ``--config`` nor ``--config-directory`` is given.
  If you pass either flag via ``TELEGRAF_OPTS``, add
  ``--config /etc/telegraf/telegraf.conf`` and
  ``--config-directory /etc/telegraf/telegraf.d`` explicitly if those files
  should still be loaded.

* **Removed plugins and options:** the deprecated ``inputs.aerospike``,
  ``inputs.sflow`` and ``outputs.amon`` plugins have been removed, along with
  the deprecated options of ``inputs.procstat``, ``inputs.tail``
  (``from_beginning``) and ``inputs.kafka_consumer``
  (``connection_strategy``).

* **Metric changes:** some plugins now report different tags or field values,
  for example ``inputs.mongodb``, ``inputs.kube_inventory``,
  ``inputs.nvidia_smi``, ``inputs.cisco_telemetry_mdt`` and the
  ``power_on_hours`` field of ``inputs.smart``. Please check any dashboards and
  queries that depend on these metrics.

To learn more, check out the official Telegraf release notes for versions
`1.39 <https://github.com/influxdata/telegraf/releases/tag/v1.39.0>`_,
`1.40 <https://github.com/influxdata/telegraf/releases/tag/v1.40.0>`_ and
`1.41 <https://github.com/influxdata/telegraf/releases/tag/v1.41.0>`_.
