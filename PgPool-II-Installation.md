# PgPool II Installation

Start by getting the rpm for [version 3.4.3 for CentOS 7](http://www.pgpool.net/yum/rpms/3.4/redhat/rhel-7-x86_64/pgpool-II-pg94-3.4.3-1pgdg.rhel7.x86_64.rpm). If you need some other version you can go [here](http://www.pgpool.net/yum/rpms/3.4/redhat/).

Open a terminal, change to the directory where you downloaded the rpm file and run:

`sudo yum localinstall file.rpm` (of course change **file.rpm** to the actual filename)

There's a useful command, **pcp**, that we use to configure and monitor PgPool II but we must first create a user and password for it:

1. On a terminal do `pcp_md5 mypassword` (use whatever password you want) and copy the output.

2. Open the file `/etc/pgpool-II/pcp.conf` and create a new line at the end with **username:md5password**, for example **myuser:34819d7beeabb9260a5c854bc85b3e44**
