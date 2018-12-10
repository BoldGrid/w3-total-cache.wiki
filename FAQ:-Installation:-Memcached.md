# Installation

## Debian/Ubuntu
```
# apt-get -y install memcached
```

## CentOS/RedHat/Other
```
yum install libevent libevent-devel memcached
```

## Manual installation
If none of the above works, you should try to install manually.

### Install libevent
```
cd /usr/local/src
wget http://monkey.org/~provos/libevent-2.0.14-stable.tar.gz
tar -xzf libevent-2.0.12-stable.tar.gz
cd libevent-2.0.12-stable
./configure && make && make install
```

Installation went successful if the output you see looks like this:
```
Libraries have been installed in: /usr/local/lib
```
Then:
```
echo "/usr/local/lib/" > /etc/ld.so.conf.d/libevent.conf
ldconfig -v
```

### Install memcached
```
cd /usr/local/src
wget http://memcached.googlecode.com/files/memcached-1.4.6.tar.gz
tar -xzf memcached-1.4.6.tar.gz
cd memcached-1.4.6
./configure && make && make install
```

## Start automatically on server boot
```
touch /etc/init.d/memcached
echo '#!/bin/sh -e' >> /etc/init.d/memcached
echo '/usr/local/bin/memcached -d -m 128 -p 11211 -u nobody -l localhost' >> /etc/init.d/memcached
chmod u+x /etc/init.d/memcached
echo '/etc/init.d/memcached' >> /etc/rc.local
```

## Start memcached
```
/etc/init.d/memcached
```

## Install PECL memcached module
Using PECL:
```
pecl install memcached
```
Or manually:
```
cd /usr/local/src
wget http://pecl.php.net/get/memcache-2.2.6.tgz
tar -xzf memcache-2.2.6.tgz
cd memcache-2.2.6
phpize && ./configure && make && make install
```

Use the memcache.ini file we prepared for you:
```
cp /path/to/your/website/wp-content/plugins/w3-total-cache/ini/memcache.ini /etc/php.d/
```

Restart Apache:
```
/etc/init.d/httpd restart
```

Test module:
```
php -r 'phpinfo();' | grep 'memcache'
```