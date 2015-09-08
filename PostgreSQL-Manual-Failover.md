# Manual Failover and Failback

This section is mostly to help you understand how a failover is executed and also how to revert a promoted Slave (effectively the new Master) back to a standby or how to bring back a failed Master as a standby.

For PostgreSQL, a server is brought up as a Slave if it meets these conditions:
- It has a **recovery.conf** file on it's data folder
- The **trigger_file** doesn't exist (with our configuration that means no `/tmp/promotedb`, you can change it on the **recovery.conf** file)

To execute a Manual Failover this is all you need to do:

1. Make sure the old Master isn't running

2. Create the **trigger file**, `/tmp/promotedb` on the most updated Slave
> you can check which slave has the most recent changes by running `psql -U postgres -h 192.168.1.1 -p 5432 -x -c "select pg_last_xlog_replay_location();"` on each and choosing the one with the highest value

3. Update the **recovery.conf** file on every other Slave to the new Master's IP address

4. Run `sudo service postgresql-9.4 restart` on each of the standby servers

5. Confirm everything went fine: [Testing Replication](PostgreSQL-Testing-Replication)
