Build the presto-kinesis connector fat-jar using instructions in the README file. You will need to augment your presto installation on coordinator and worker nodes to make sure the connector is loaded and configured properly. We will use ``$PRESTO_HOME`` to refer to the presto installation directory.

* Edit file ``$PRESTO_HOME/etc/config.properties`` and add ``kinesis`` to the ``datasources`` property
* Dump a ``kinesis.properties`` file in ``$PRESTO_HOME/etc/catalog`` directory.
* Create directory ``$PRESTO_HOME/etc/kinesis`` and dump <tablename>.json file. There should be one file for every presto-kinesis table
* Create directory ``$PRESTO_HOME/plugin/presto-kinesis`` and dump the single fat jar under this directory.
