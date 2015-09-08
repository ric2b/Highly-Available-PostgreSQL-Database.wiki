# PgPool II Installation

Start by getting the rpm for [version 3.4.3 for CentOS 7](http://www.pgpool.net/yum/rpms/3.4/redhat/rhel-7-x86_64/pgpool-II-pg94-3.4.3-1pgdg.rhel7.x86_64.rpm). If you need some other version you can go [here](http://www.pgpool.net/yum/rpms/3.4/redhat/).

Open a terminal, change to the directory where you downloaded the rpm file and run:

`sudo yum localinstall file.rpm` (of course change **file.rpm** to the actual filename)

There's a useful command, **pcp**, that we use to configure and monitor PgPool II but we must first create a user and password for it:

1. On a terminal do `pcp_md5 mypassword` (use whatever password you want) and copy the output.

2. Open the file `/etc/pgpool-II/pcp.conf` and create a new line at the end with **username:md5password**, for example **myuser:34819d7beeabb9260a5c854bc85b3e44**

3. Open the file `/etc/pgpool-II/pool_hba.conf` and configure it just like you did in [this section](PostgreSQL-Master-Configuration).

4. Now open `/etc/pgpool-II/pgpool.conf` and change the following settings to these values:

  - `backend_hostname0 = '192.168.1.1'`
  - `backend_port0 = 5432`
  - `backend_weight0 = 1`
  - `backend_data_directory0 = '/var/lib/postgresql/9.2/main/'`
  - `backend_flag0 = 'ALLOW_TO_FAILOVER'`

  > Note: you need the above 5 lines for each of the PostgreSQL machines, so go ahead and repeat them for each missing machine. **You have to change the number at the end of each setting name**. So, for the second machine you can have **backend_hostname1** and so on.

  - `master_slave_mode = on`
  - `master_slave_sub_mode = 'stream'`
  - `port = 5432` - Use the standard PostgreSQL port
  - `load_balance_mode = on`
  - `health_check_period = 5` - in seconds, change this if you want different delays before initiating a PostgreSQL failover
  - `use_watchdog = on`
  - `delegate_IP = 192.168.1.111` - This is the virtual IP, you must choose one that isn't being used
  - `wd_hostname = '192.168.1.100'` - This is the IP of **this** PgPool II server **Remember that this setting must be different for each PgPool server, they point to each other**
  - `wd_port = 9000`
  - `if_up_cmd = 'ifconfig eth0:111 inet $_IP_$ netmask 255.255.255.0'`
  - `if_down_cmd = 'ifconfig eth0:111 down'`
  - `wd_interval = 3`
  - `other_pgpool_hostname0 = '192.168.1.101'`
  - `other_pgpool_port0 = 5432`
  - `other_wd_port = 9000`


  (You can check what all the settings are [here](http://www.pgpool.net/docs/latest/pgpool-en.html))
