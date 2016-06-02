
### Installation

This installation is for Postgres 9.4 on Linux Ubuntu 16.04 with "openssh-server" installed.

Update the repository sources:

`sudo su`

`touch /etc/apt/sources.list.d/pgdg.list`

`nano /etc/apt/sources.list.d/pgdg.list`

Add the following line

`deb http://apt.postgresql.org/pub/repos/apt/ xenial-pgdg main`

Then run:

`apt-get update`

`apt-get install postgresql-9.4 postgresql-client-9.4 pgadmin3`



### Basic Server Setup
To start off, we need to set the password of the PostgreSQL user (role) called "postgres"; we will not be able to access the server externally otherwise. As the local “postgres” Linux user, we are allowed to connect and manipulate the server using the psql command.

In a terminal, type:

`sudo -u postgres psql postgres`

this connects as a role with same name as the local user, i.e. "postgres", to the database called "postgres" (1st argument to psql).

Set a password for the "postgres" database role using the command:

`\password postgres`

and give your password when prompted. Type Control+D or \q to exit the posgreSQL prompt.

To create the first database, which we will call "emailator", simply type:

`sudo -u postgres createdb emailator`

Then to activate the extension, install the adminpack "extension" in the "postgres" database:

`sudo -u postgres psql`

`CREATE EXTENSION adminpack;`



### Allow Remote Connections

Edit the following file:

`nano /etc/postgresql/9.4/main/pg_hba.conf`

Append the following configuration lines to give access to 192.168.1.0/24 network:

`host all all 192.168.1.0/24 trust`


`nano /etc/postgresql/9.4/main/postgresql.conf`

Find configuration line that read as follows:

`listen_addresses='localhost'`

Next set IP address(es) to listen on; you can use comma-separated list of addresses; defaults to ‘localhost’, and ‘*’ is all ip address:

`listen_addresses='*'`


Then restart Postgres

`service postgresql restart`