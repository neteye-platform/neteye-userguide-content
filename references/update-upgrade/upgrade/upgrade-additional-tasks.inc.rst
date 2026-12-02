Keycloak in Kubernetes and the |ne| Operator
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

After a successful upgrade, you will be required to perform and verify the migration of the Keycloak systemd/pcs
instance to the new Keycloak deployment in Kubernetes, which will be an upgrade prerequisite check for future releases.
To automate this process, the product ships 3 utility tools and scripts that allow you to perform the validation and
migration.

1. :command:`neteye config auth switch-to-kube`:
   This command will switch the authentication configuration from the systemd/pcs instance to the new Keycloak
   deployment in Kubernetes by updating the necessary configuration files. After successful execution, the systemd/pcs
   instance will be disabled, and you will be required to test the new environment to ensure that authentication is
   working as expected.
2. :command:`neteye config auth rollback-from-kube`:
   Should any issues arise with the new Keycloak deployment in Kubernetes, this command will allow you to roll back the
   authentication configuration to the previous systemd/pcs instance by restoring the necessary configuration files.
3. :command:`neteye config auth cleanup-keycloak-pcs`:
   Finally, once you are satisfied with the new Keycloak deployment, this command will clean up the old systemd/pcs
   instance by removing any remaining configuration files and data related to the previous Keycloak deployment. Backups
   of the old configuration files will be created in the :file:`/root/keycloak_upgrade_<timestamp>.bck` directory. This
   step is non-reversible, and you will not be able to roll back to the previous systemd/pcs instance
   after executing this command.

ZMQ Encryption between nProbe and ntopng
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

|ne| |neteye_version| ships ntopng 7, which can encrypt the ZMQ messages that nProbe sends to ntopng. New |ne|
installations encrypt these messages from the start. On installations upgraded from |neteye_previous_version|,
encryption stays disabled: ntopng and all nProbes, including the one running on |ne|, keep exchanging cleartext
messages. This gives you time to configure the *remote nProbes*, that is, nProbes installed outside |ne| that send
their flows to ntopng, as they cannot be configured automatically.

.. warning:: Remote nProbes up to version 10 send cleartext messages unless they are configured with a key. Starting
   from version 11, nProbe instead encrypts the messages by default with a public builtin key, which ntopng rejects as
   long as encryption is disabled. If you update a remote nProbe to version 11 or later before enabling encryption, add
   the option ``--zmq-disable-encryption`` to its configuration, as described in :ref:`ntopng-remote-nprobes`,
   otherwise ntopng will no longer receive its flows.

ZMQ encryption will be mandatory from the next |ne| version: an upgrade prerequisite check will prevent the upgrade until
encryption is enabled.

The upgrade has already generated the key pair used for the encryption and stored it in
:file:`/neteye/shared/ntopng/conf/zmq_encryption_keypair.json`. When you enable encryption, |ne| configures the
nProbe running on |ne|, including any additional ``nprobe@<name>`` instances, automatically. Only remote nProbes must be
configured by hand. Whether encryption is enabled is stored in
:file:`/neteye/shared/ntopng/conf/zmq_encryption_mode`, which contains ``disabled`` after the upgrade.

.. warning:: Once encryption is enabled, ntopng will discard the messages of every nProbe not configured with the public
   key, and an nProbe configured with any key cannot talk to an ntopng with encryption disabled. Follow the steps below
   in the given order so that the flows of the remote nProbes are only lost for the short time between steps 5 and 6.

To enable ZMQ encryption:

#. Identify the remote nProbes. On a single node, or on the cluster node where ntopng is running, list the hosts
   connected to the ntopng ZMQ collector::

     neteye# ss -tn state established '( sport = :5556 )'

   Every peer address that is not a |ne| node belongs to a remote nProbe. The upgrade prerequisite check also lists them
   when it fails. Remote nProbes that are not running at the moment are not listed, so check your inventory too.

#. Read the public key::

     neteye# jq -r .public /neteye/shared/ntopng/conf/zmq_encryption_keypair.json

   The public key is not confidential and can be copied to the remote nProbes. The ``secret`` value in the same file is
   ntopng's private key: never copy it to other systems.

#. On every remote nProbe, add the option ``--zmq-encryption-key=<public_key>`` to its configuration, as described in
   :ref:`ntopng-remote-nprobes`, and remove the option ``--zmq-disable-encryption`` if present, but **do not restart
   it yet**: until it is restarted, the nProbe will continue sending cleartext messages. nProbe supports encryption starting
   from version 9.0: update older remote nProbes before this step, taking into account the warning above.

#. Write ``enabled`` to the mode file. The file is part of the shared ntopng configuration, so on clusters you should run
   the command only on the node where the ntopng DRBD resource is mounted::

     neteye# echo enabled > /neteye/shared/ntopng/conf/zmq_encryption_mode

#. Apply the configuration::

     neteye# neteye install --restrict-services-to ntopng

   A warning will appear, saying ``The following dependencies were not specified: redis. Are you sure you want to
   continue?``. This is expected: confirm by typing ``y``.

   This configures ntopng with the private key and the nProbes running on |ne| with the public key, and restarts them.

#. Restart the remote nProbes, for example with :command:`systemctl restart nprobe`.

#. Verify that encryption is enabled by running the upgrade prerequisite check (on clusters do this on the node where the
   ntopng DRBD resource is mounted)::

     neteye# /usr/share/neteye/scripts/upgrade/upgrade-prerequisite-checks/060_check_ntopng_zmq_encryption_enabled.sh

   It must print ``[i] OK``. Then check in ntopng that the flows of the remote nProbes are being received again.

If you cannot complete the configuration of the remote nProbes, you can temporarily go back by writing ``disabled`` to
the mode file and running :command:`neteye install --restrict-services-to ntopng` again. In that case, remember to
also remove the
``--zmq-encryption-key`` option from the remote nProbes, add the option ``--zmq-disable-encryption`` to the remote
nProbes with version 11 or later, and restart the service. But remember that encryption must be enabled before upgrading
to the next |ne| version.
