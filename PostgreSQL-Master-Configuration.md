# Configuring the Master for Streaming Replication

Open `/var/lib/pgsql/9.4/data/postgresql.conf` with a text editor then find and change the following lines:
- `wal_level = hot_standby`
- `max_wal_senders = 4` (or however many slaves you plan to use)
- `synchronous_standby_names = '*'`
- `wal_keep_segments = 100`
- `hot_standby = on`

To allow replication from other machines open `/var/lib/pgsql/9.4/data/pg_hba.conf` add however many lines like these you need (one for each slave) :

`host replication replicador 192.168.1.1/32 trust`

Of course you'll need to change the IP address of each machine. You can also use the [subnet mask](https://en.wikipedia.org/wiki/Subnetwork#IPv4_subnetting) to add a whole bunch of IP's with a single line, for example `host replication replicador 192.168.1.1/24 trust` includes all IP's that start with **192.168.1**

Then open a terminal and run the following commands:

1. `sudo su postgres`

2. `psql`

3. `create user replicador replication;` (don't forget the semicolon)

4. `\du+` (check if the user was indeed created)

5. `\q` to quit psql

6. `exit` to go back to your user

7. `sudo service postgresql-9.4 restart`

And we're done with the Master server for now :)
