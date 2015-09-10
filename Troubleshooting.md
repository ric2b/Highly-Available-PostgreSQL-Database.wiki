# Troubleshooting

The logs are usually the best place to start when trying to find out what the problem is. Try to figure out what machine or architecture layer has issues and then do `tail -f filename`  on the relevant log to see what's happening (this simply opens the file on the last lines and continuosly updates).

PostgreSQL: `/var/lib/pgsql/9.4/data/pg_log/`
> There is a different log file for each weekday in this folder

PgPool II: `/etc/pgpool-II/pgpool.log`

Failover Script: `/etc/pgpool-II/failover.log`
