# Configuring a Streaming Replication Slave

Install PostgreSQL [like you did for the Master server](PostgreSQL-Installation.md) except you don't have to follow the **Starting a server as a Master** section.

>Don't worry if you already followed the steps for that section, you simply have to stop the server and delete the data folder so open up your trusty terminal and do:

>1. `sudo service postgresql-9.4 stop`
>2. `sudo rm -rf /var/lib/pgsql/9.4/data`

Now we need to replicate the database from the Master to our new slave:

1. `sudo su postgres`

2. `pg_basebackup -D /var/lib/pgsql/9.4/data -h 192.168.1.1 -U replicador` (change the IP address to your Master server's address)

Open the folder `/var/lib/pgsql/9.4/data` and create inside it the file **recovery.conf** ***AS THE POSTGRES USER***, with the following contents:

> standby_mode=on

> trigger_file='/tmp/promotedb'

> primary_conninfo='host=192.168.1.1 port=5432 user=replicador application_name=postgresql1'

> recovery_target_timeline='latest'

**primary_conninfo** is the Master server, so set the IP address and port accordingly, 5432 is the default port. **application_name** is the name you want this machine to identify itself as to the Master.

On a terminal run:

2. `sudo service postgresql-9.4 start`
