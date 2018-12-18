## Server Preparation
_Time required: ~1 minute_

Install yum if you don't already have it. Then, if you like, you can update all of your installed software, but do so only if you have the experience and time to double check configurations afterward:

```
yum update
```

Install PECL:

```
yum install php-pear
```

Install the PHP Development package:

```
yum install php-devel
```

Install apxs with the following command:

```
yum install httpd-devel
```

Make sure GCC is up-to-date:

```
yum install gcc make
```

Make sure ZLIB is fully installed:

```
yum install zlib-devel
```

Make sure PCRE is fully installed:

```
yum install pcre-devel
```

## Installation and Configuration Instructions:
* [[Apache Web Server|FAQ:-Installation:-Apache-Web-Server]]
* [[Nginx Web Server|FAQ:-Installation:-Nginx-Web-Server]]
* [[Memcached Service|FAQ:-Installation:-Memcached-Server]]
* [[PHP Modules|FAQ:-Installation:-PHP-Modules]]
* [[Redis Module|FAQ:-Installation:-Redis-Server]]
* [[Varnish Reverse Proxy|FAQ:-Installation:-Varnish-Server]]