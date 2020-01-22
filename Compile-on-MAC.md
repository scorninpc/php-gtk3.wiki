Tested on 10.15.2

# Compile PHP

```
$ brew install bison@3.5
$ brew install autoconf automake libtool re2c bison flex git
$ git clone -b PHP-7.4 https://github.com/php/php-src.git php7.4
$ ./buildconf
$ ./configure --disable-all --enable-cli --prefix=/opt/php
$ sudo make install
```

# Compile PHP-CPP

```
$ git clone https://github.com/scorninpc/PHP-CPP php-cpp
```

Change php-config on Makefile to /opt/php/bin/php-config

```
$ make 
$ sudo make install
```

# Download Gtk 

```
$ brew install gtk+3 gtksourceview3 libglade pkg-config
```

# Compile PHP-GTK3

```
$ git clone https://github.com/scorninpc/php-gtk3.git
$ make
```

# Test

```
/opt/php/bin/php -dextension=./php-gtk3.so test.php
```