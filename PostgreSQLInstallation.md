# PostgreSQL Installation
I actually had to install PostgreSQL on both machines with CentOS 6.5 and CentOS 7.1, so you get instructions for both ;)

So here we go:

Get the rpm for your distribution, [CentOS 6](http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-1.noarch.rpm) or [CentOS 7](http://yum.postgresql.org/9.4/redhat/rhel-7-x86_64/pgdg-centos94-9.4-1.noarch.rpm) (these links are for x64, you can go [here](http://yum.postgresql.org/repopackages.php#pg94) if you need x86 or want to install on another Gnu/Linux distro)

Open a terminal, change to the directory where you saved the rpm file and run the following commands:
1. `sudo rpm -Uvh file.rpm`, substituting **file.rpm** with the one you got

2. `sudo yum install postgresql94-server postgresql94-contrib`

3. `sudo chkconfig postgresql-9.4 on`

# Starting the Master server

1. CentOS 6: `sudo service postgresql-94 initdb`

   CentOS 7: `sudo /usr/pgsql-9.4/bin/postgresql-94-setup initdb`

2. CentOS 6: `sudo service postgresql-94 start`

   CentOS 7: `sudo systemctl start postgresql-94`

The server is now running but before we can issue some SQL queries we need to change the **pg_hba.conf** file, which has the rules about how to accept connections.
You can check [here](http://www.postgresql.org/docs/9.1/static/auth-pg-hba-conf.html) for the documentation about the file but for now you just have to change a single line.
It's located on **/var/lib/pgsql/9.4/data/pg_hba.conf**.

1. Find the line `host    all             all             127.0.0.1/32            ident` and replace **ident** with **trust**

2. On a terminal run `sudo service reload postgresql-94` to reload the config file

3. Run `pgsql -U postgres -h localhost -p 5432` 
   (check [here](http://www.postgresql.org/docs/9.4/static/app-psql.html) for more information about the PostgreSQL client)

You can now issue SQL queries. Don't forget to end them with a `;`. Exit with `\q`.

# Configure Streaming Replication
