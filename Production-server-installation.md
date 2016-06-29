## CentOS settings

### Add NTP for date sync

    sudo yum install ntp
    sudo chkconfig ntpd on
    sudo ntpdate time.apple.com

    sudo mv /etc/localtime /etc/localtime.bak
    sudo ln -s /usr/share/zoneinfo/Europe/Madrid /etc/localtime

### Add additional SWAP memory

[how-to-add-swap-on-centos-7](https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-centos-7)

### Add a new user account (as root)

    sudo useradd emovix
    sudo passwd emovix

Grant admin privileges to the user:

    gpasswd -a emovix wheel

Based on CentOS minimal install.

```
sudo yum update
sudo yum groupinstall "Base"
```

### Disable SeLinux

    sudo sestatus
    sudo vim /etc/sysconfig/selinux

Change the line ```SELINUX=enforcing``` to:

    SELINUX=disabled

Then reboot the server:

    sudo reboot

### Disable firewall (optional)

    sudo systemctl disable firewalld

### Add iptables-services to manage firewall (optional)

    sudo systemctl stop firewalld
    sudo systemctl mask firewalld
    sudo yum install iptables-services
    sudo systemctl enable iptables
    # Open the desired ports and add the desired rules
    sudo iptables -A INPUT -p tcp -m tcp --dport 80 -j ACCEPT
    sudo iptables -A INPUT -p tcp -m tcp --dport 8081 -j ACCEPT
    sudo service iptables save
    # Or:
    #sudo iptables-save | sudo tee /etc/sysconfig/iptables
    sudo systemctl restart iptables


### Install fail2ban (optional)

Fail2ban prevents SSH brute-force attacks.

    sudo yum install fail2ban -y

To configure the fail2ban properties:

    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
    sudo vim /etc/fail2ban/jail.local

Change the line ```enabled = false``` to:

    enabled = true

And save the file. Then restart the service:

    sudo systemctl restart fail2ban.service

If restarting the service returns an error, try:

    /usr/bin/fail2ban-client -v -v start

The logs should give you a hint of what is going wrong. Probably it can be due to not having the Apache server installed.

## Install Oracle Java Server JRE (as root)

    sudo mkdir /usr/java
    cd /usr/java
    sudo wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F; oraclelicense=accept-securebackup-cookie" \
    "http://download.oracle.com/otn-pub/java/jdk/8u72-b15/server-jre-8u72-linux-x64.tar.gz"
    sudo tar zxvf server-jre-8u72-linux-x64.tar.gz
    sudo chown root:root -R jdk1.8.0_72/
    sudo rm server-jre-8u72-linux-x64.tar.gz
    sudo ln -s /usr/java/jdk1.8.0_72/ latest
    sudo ln -s /usr/java/latest default
    sudo alternatives --install /usr/bin/java java /usr/java/default/bin/java 20000
    sudo alternatives --install /usr/bin/javac javac /usr/java/default/bin/javac 20000
    sudo alternatives --install /usr/bin/jar jar /usr/java/default/bin/jar 20000
    cd
    java -version

## Install Apache Tomcat 8

    cd /opt
    sudo wget http://ftp.cixug.es/apache/tomcat/tomcat-8/v8.0.35/bin/apache-tomcat-8.0.35.tar.gz
    sudo tar xzf apache-tomcat-8.0.35.tar.gz

    echo "export CATALINA_HOME=\"/opt/apache-tomcat-8.0.35\"" >> ~/.bashrc
    source ~/.bashrc

    cd /opt/apache-tomcat-8.0.35
    sudo ./bin/startup.sh

### Setup user accounts

Edit ``conf/tomcat-users.xml`` file and paste inside ``<tomcat-users> </tomcat-users>`` tags.

    <!-- user manager can access only manager section -->
    <role rolename="manager-gui" />
    <user username="manager" password="_SECRET_PASSWORD_" roles="manager-gui" />

    <!-- user admin can access manager and admin section both -->
    <role rolename="admin-gui" />
    <user username="admin" password="_SECRET_PASSWORD_" roles="manager-gui,admin-gui" />

## Install MySQL Server

    sudo rpm -Uvh http://dev.mysql.com/get/mysql-community-release-el7-5.noarch.rpm
    sudo yum update
    sudo yum install mysql-server
    
    sudo /sbin/service mysqld start
    sudo /usr/bin/mysql_secure_installation

    sudo chkconfig mysqld on

### Create MySQL user and database

    CREATE USER 'emovix'@'localhost' IDENTIFIED BY 'em0v1x';
    GRANT ALL PRIVILEGES ON * . * TO 'emovix'@'localhost';
    FLUSH PRIVILEGES;

    mysql -h localhost -u emovix -p
    CREATE DATABASE emovix;

## Install MongoDB

[Detailed instructions](https://docs.mongodb.org/v3.0/tutorial/install-mongodb-on-red-hat/)
[Detailed instructions](http://docs.mongodb.org/master/tutorial/install-mongodb-on-red-hat/?_ga=1.250292613.2067576636.1438605551)

    sudo vim /etc/yum.repos.d/mongodb-org-3.0.repo

Add this to the file:

    [mongodb-org-3.0]
    name=MongoDB Repository
    baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
    gpgcheck=0
    enabled=1

Then:

    sudo yum update
    sudo yum install -y mongodb-org
    sudo service mongod start

    # To check MongoDB logs
    tail -f /var/log/mongodb/mongod.log

    # To start MongoDB at system startup
    sudo chkconfig mongod on

### Add user authentication

https://docs.mongodb.org/manual/tutorial/enable-authentication/

https://docs.mongodb.org/manual/tutorial/manage-users-and-roles/

### Login with a user to mongo

    mongo emovix --username emovix --password



### Remove mongo warnings

For this warning:

```
** WARNING: Readahead for /var/lib/mongo is set to 4096KB
**          We suggest setting it to 256KB (512 sectors) or less
**          http://dochub.mongodb.org/core/readahead
```

Add this line in the 'start' section of the ``/etc/init.d/mongod `` file:

    blockdev --setra 256 /dev/sda1

For this warning:

```
** WARNING: /sys/kernel/mm/transparent_hugepage/enabled is 'always'.
**        We suggest setting it to 'never'
** WARNING: /sys/kernel/mm/transparent_hugepage/defrag is 'always'.
**        We suggest setting it to 'never'
```

Follow this guide: https://docs.mongodb.org/manual/tutorial/transparent-huge-pages/

For this warning:

```
** WARNING: soft rlimits too low. rlimits set to 4096 processes, 64000 files. Number of processes should be at least 32000 : 0.5 times number of files.
```

Add these lines to the ``/etc/security/limits.conf`` file:

    mongod          soft    nproc           64000
    mongod          soft    nofile          64000

Reboot the machine.


### Create MongoDB indexes

    mongo
    use emovix
    db.twitterStatus.createIndex( { "id": 1 }, { unique: true } )
    db.twitterStatus.createIndex( { "timestamp_ms": 1 } )
    db.twitterStatus.createIndex( { coordinates: "2dsphere" } )
    db.twitterStatus.createIndex( { "language_detections.language": 1 } )

    db.twitterUser.createIndex( { "screen_name": 1}, { unique: true } )

    db.twitterUserMonitor.createIndex( { "screen_name": 1 }, { unique: true } )

    db.twitterUserSnapshot.createIndex( { "screen_name": 1 } )

    db.uk_twitterStatus.createIndex( { "id": 1 }, { unique: true } )
    db.uk_twitterStatus.createIndex( { "timestamp_ms": 1 } )
    db.uk_twitterStatus.createIndex( { coordinates: "2dsphere" } )
    db.uk_twitterStatus.createIndex( { "language_detections.language": 1 } )

    db.uk_twitterUser.createIndex( { "screen_name": 1}, { unique: true } )

    db.twitterGeocoding.createIndex( { "location": 1 }, { unique: true } )
    db.twitterUser.createIndex( { location_geocoding: "2dsphere" } )

If the twitterUser index fails, run this command to remove duplicate entries:

    var keys = {}; db.twitterUser.find().forEach(function(doc) { var key = doc.screen_name; if (keys[key]) { db.twitterUser.remove({_id: doc._id}); } else { keys[key] = true; } });

# Python

    sudo yum -y install python-pip
    sudo yum -y install nodejs
    sudo yum -y install npm
    sudo yum -y install git
    sudo yum -y install python-devel
    sudo pip install virtualenv

Remove Insecure Platform Warning:

    sudo pip install requests==2.5.3

### Install Mongo Express

[Mongo Express](https://www.npmjs.com/package/mongo-express) is a GUI for MongoDB.

    sudo mkdir /opt/emovix
    sudo chown emovix:emovix /opt/emovix/
    cd /opt/emovix/
    sudo npm -g install npm
    npm install mongo-express
    cd node_modules/mongo-express/
    mv config.default.js config.js
    vim config.js

Modify these lines to add desired user and password:

```
  basicAuth: {
    username: process.env.ME_CONFIG_BASICAUTH_USERNAME || 'myuser',
    password: process.env.ME_CONFIG_BASICAUTH_PASSWORD || 'mypassword'
  },
```

Modify the baseURL config parameter to ``/mongo`` if using nginx.

# Install eMOVIX applications

    cd /opt/emovix
    git clone https://github.com/eMOVIX/emovix-twitter-streaming.git
    git clone https://github.com/eMOVIX/emovix-twitter-search.git
    
Edit config.json files with your data:

    vim /opt/emovix/emovix-twitter-streaming/config.json
    vim /opt/emovix/emovix-twitter-search/config.json


# Install Supervisor

[Setting Up Python and Supervisor on CentOS](https://rayed.com/wordpress/?p=1496)

[Monitoring Processes with Supervisord](https://serversforhackers.com/monitoring-processes-with-supervisord)

    sudo pip install supervisor
    echo_supervisord_conf > supervisord.conf
    sudo mv supervisord.conf /etc/supervisord.conf
    sudo mkdir /etc/supervisord.d/
    sudo vim /etc/supervisord.conf

Update the following lines of the ```/etc/supervisord.conf``` file ([source](http://superuser.com/questions/1069276/unix-var-run-supervisor-sock-no-such-file)):

    [supervisorctl]
    serverurl=unix:///var/run/supervisor.sock

    [unix_http_server]
    file=/var/run/supervisor.sock

Add these lines at the end of the file:

    [include]
    files = /etc/supervisord.d/*.conf

## Setup Supervisor to run automatically

    sudo vim /etc/rc.d/init.d/supervisord

    #!/bin/sh
    #
    # /etc/rc.d/init.d/supervisord
    #
    # Supervisor is a client/server system that
    # allows its users to monitor and control a
    # number of processes on UNIX-like operating
    # systems.
    #
    # chkconfig: - 64 36
    # description: Supervisor Server
    # processname: supervisord

    # Source init functions
    . /etc/rc.d/init.d/functions

    prog="supervisord"

    prefix="/usr/"
    exec_prefix="${prefix}"
    prog_bin="${exec_prefix}/bin/supervisord"
    PIDFILE="/var/run/$prog.pid"

    start()
    {
           echo -n $"Starting $prog: "
           daemon $prog_bin --pidfile $PIDFILE
           [ -f $PIDFILE ] && success $"$prog startup" || failure $"$prog startup"
           echo
    }

    stop()
    {
           echo -n $"Shutting down $prog: "
           [ -f $PIDFILE ] && killproc $prog || success $"$prog shutdown"
           echo
    }

    case "$1" in

     start)
       start
     ;;

     stop)
       stop
     ;;

     status)
           status $prog
     ;;

     restart)
       stop
       start
     ;;

     *)
       echo "Usage: $0 {start|stop|restart|status}"
     ;;

    esac


    sudo chmod +x /etc/rc.d/init.d/supervisord
    sudo chkconfig --add supervisord
    sudo chkconfig supervisord on
    sudo service supervisord start

## Add desired applications

    sudo vim /etc/supervisord.d/emovix_twitter_streaming.conf

    [program:emovix_twitter_streaming]
    directory=/opt/emovix/emovix-twitter-streaming
    command=/usr/bin/python emovix_twitter_streaming.py
    # Use this command instead if using virtualenv:
    # command=/opt/emovix/emovix-twitter-streaming/venv/bin/python emovix_twitter_streaming.py
    autostart=true
    autorestart=unexpected
    redirect_stderr=True

    sudo vim /etc/supervisord.d/emovix_twitter_detectlang.conf

    [program:emovix_twitter_detectlang]
    directory=/opt/emovix/emovix-twitter-detectlang
    command=/opt/emovix/emovix-twitter-detectlang/venv/bin/python emovix-twitter-detectlang.py
    autostart=true
    autorestart=unexpected
    redirect_stderr=True


    sudo vim /etc/supervisord.d/emovix_twitter_geocoding.conf

    [program:emovix_twitter_geocoding]
    directory=/opt/emovix/emovix-twitter-geocoding
    command=/opt/emovix/emovix-twitter-geocoding/venv/bin/python emovix_twitter_geocoding.py
    autostart=true
    autorestart=unexpected
    redirect_stderr=True

    sudo vim /etc/supervisord.d/mongo_express.conf

    [program:mongo_express]
    directory=/opt/emovix/node_modules/mongo-express
    command=/usr/bin/node app
    autostart=true
    autorestart=unexpected
    redirect_stderr=True

    sudo supervisorctl
    supervisor> reread
    supervisor> add emovix_twitter_streaming
    supervisor> add mongo_express
    supervisor> status

## Fixing supervisorctl errors

Error:

    unix:///tmp/supervisor.sock no such file

Fix:

    sudo service supervisord restart


Experimental:

```
sudo touch /var/run/supervisor.sock
sudo chmod 777 /var/run/supervisor.sock
sudo service supervisord restart
```

# Install Nginx

    sudo yum install nginx
    sudo chkconfig nginx on
    sudo service nginx start