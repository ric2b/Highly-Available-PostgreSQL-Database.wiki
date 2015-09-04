# What is this?
This project is the main objective of my 7 week internship at [Multicert](http://www.multicert.com).

The aim of the project is to make a client transparent SQL database system capable of losing at least one machine with minimal or zero downtime that also uses the redundant machines to improve performance. These objectives are limited to the local network, meaning that making the Internet access redundant is beyond the scope of the project.

# Is it for me?
If you have a database that you *need* to keep on-line all the time, you should be looking at solutions like this one.
Keep in mind that depending on what your database needs are, you might be better off using different topologies or even different database management systems. It can be very hard to migrate your data later on when you find out.

You should especially look at the differences between SQL and No-SQL databases.

# Why use PostgreSQL?
There are quite a few SQL database management systems but PostgreSQL stands out as one of the few free ones and for being a community driven open-source project with regular updates.
There are also many projects built to add functionality to PostgreSQL (like PgPool II, which is used here).

# Requirements
You can create this setup with as little as 2 machines, each running one instance of PostgreSQL (one master and one slave) and PgPool II (one primary and one backup).
You can increase performance by moving the PgPool instances to their own machines and by adding extra PostgreSQL slaves, increasing read performance.

PgPool II at the moment (09/2015) only supports Linux Machines.

I used CentOS so if you're on a different GNU/Linux distribution some things might work differently.