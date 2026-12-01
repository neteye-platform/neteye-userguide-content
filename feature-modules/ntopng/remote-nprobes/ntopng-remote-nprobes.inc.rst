Besides the nProbe running on |ne|, nProbes installed on other systems, called *remote nProbes*, can send their flows
to ntopng. ntopng acts as a `ZMQ collector <https://www.ntop.org/guides/ntopng/using_with_other_tools/nprobe_collector_mode.html>`_
on TCP port 5556 (see :ref:`table-ntopng-port-req`), and every nProbe connects to it as the connection initiator.

All ZMQ messages between nProbe and ntopng are encrypted. During :command:`neteye install`, |ne| generates a dedicated
key pair and stores it in :file:`/neteye/shared/ntopng/conf/zmq_encryption_keypair.json`: ntopng uses the private
key (``secret``), while each nProbe must be configured with the public key (``public``). |ne| automatically configures
the nProbe running on |ne|, including any additional ``nprobe@<name>`` instances. Remote nProbes must be configured by
hand.

.. TODO(NTOPNG-90): remove in NetEye 4.52, together with the update/upgrade Additional Tasks: every installation
   reaching 4.52 has ZMQ encryption enabled.

.. note:: On installations upgraded from |ne| 4.50, ZMQ encryption may still be disabled, that is,
   :file:`/neteye/shared/ntopng/conf/zmq_encryption_mode` contains ``disabled``. In this case, ntopng cannot receive
   the flows from an nProbe configured with the ``--zmq-encryption-key`` option below:

   * On nProbe version 10 or earlier, omit the ``--zmq-encryption-key`` option: without it, nProbe sends cleartext
     messages.
   * On nProbe version 11 or later, replace the ``--zmq-encryption-key`` option with ``--zmq-disable-encryption``:
     without either option, nProbe will encrypt the messages with a public builtin key, which ntopng rejects.

   Configure the key when enabling encryption as described in the *Additional Tasks* section of the
   :ref:`upgrade procedure <upgrade-additional-steps-single>`.

To configure a remote nProbe:

#. On |ne|, read the public key::

     neteye# jq -r .public /neteye/shared/ntopng/conf/zmq_encryption_keypair.json

#. In the configuration file of the remote nProbe, for example :file:`/etc/nprobe/nprobe.conf`, add the following
   options, where ``<neteye_fqdn>`` is the FQDN through which the nProbe reaches |ne|. On a cluster, use the FQDN of
   the Cluster IP (ntopng always runs on the node holding the ``cluster_ip`` resource)::

     --zmq=tcp://<neteye_fqdn>:5556
     --zmq-probe-mode
     --zmq-encryption-key=<public_key>

   If you set the options on the command line instead, enclose the key in single quotes: it may contain characters
   that have a special meaning for the shell.

#. Restart the nProbe, for example with :command:`systemctl restart nprobe`.

#. Check in ntopng that the flows of the nProbe are being received.

The key pair and the mode file are part of the shared ntopng configuration: they are kept across updates and upgrades
and, on a cluster, move together with the ntopng DRBD resource. Do not edit the
:file:`zmq_encryption.conf` files that |ne| generates in :file:`/neteye/shared/ntopng/conf/ntopng.conf.d/` and
:file:`/neteye/shared/nprobe/conf/nprobe.conf.d/`, as the next :command:`neteye install` will overwrite them.

.. seealso:: The `nProbe documentation <https://www.ntop.org/guides/nprobe/index.html>`__ describes the ZMQ options
   in detail.
