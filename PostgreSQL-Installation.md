# PostgreSQL Installation
I actually had to install PostgreSQL on both machines with CentOS 6.5 and CentOS 7.1, so you get instructions for both ;)

So here we go:

Get the version 9.4 rpm for your distribution, [CentOS 6](http://yum.postgresql.org/9.4/redhat/rhel-6-x86_64/pgdg-centos94-9.4-1.noarch.rpm) or [CentOS 7](http://yum.postgresql.org/9.4/redhat/rhel-7-x86_64/pgdg-centos94-9.4-1.noarch.rpm) (these links are for x64, you can go [here](http://yum.postgresql.org/repopackages.php#pg94) if you need x86 or want to install on another Gnu/Linux distro)

Open a terminal, change to the directory where you saved the rpm file and run the following commands:
1. `sudo rpm -Uvh file.rpm`, substituting **file.rpm** with the one you got

2. `sudo yum install postgresql94-server postgresql94-contrib`

3. `sudo chkconfig postgresql-9.4 on`
