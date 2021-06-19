# Using Origami SMTP with PHP in Development

Origami SMTP can be used with PHP in development.  One of the easiest ways is to use a SMTP library such as [PHPMailer][1].  It can also be used naitively but configuration can be a little harder depending on your operating system.  This guide will cover how to set this up with Windows and Debian based Linux distros.

## Debian Based Systems

PHP uses Sendmail on Linux systems and therefore most settings are ignored in php.ini.  So, to accomplish sending email through SMTP we have to use msmtp, which serves as a substitute for sendmail.

This guide assumes Apache and PHP 7.2 some commands may need to be changed to reflect your web server and PHP version.

First, install msmtp.

```sh
sudo apt-get install msmtp
```

Second create a configuration file.  I use vim but you can use the editor of your choosing.

```sh
sudo vim /etc/msmtp_php
```

Place the following in the file and save:

```txt
account origami
tls on
tls_certcheck off
auth on
host localhost
port 2525
user john.doe@example.com
from john.doe@example.com
password iLove0rigami
```

Change owner of settings:

```sh
sudo chown www-data:www-data /etc/msmtp_php
```

Change the permissions of settings file to only be read/written by owner:

```sh
sudo chmod 600 /etc/msmtp_php
```

Finally, change the send mail path in php.ini:

```sh
sudo vim /etc/php/7.4/apache2/php.ini
```

Find, sendmail_path and change it to the following:

```ini
sendmail_path = "/usr/bin/msmtp -C /etc/msmtp_php -a origami -t"
```

Everything should be setup now.

## Windows Systems

Open your php.ini file.

Find the line that reads `SMTP =` and change it to:

```ini
SMTP = localhost
```

Then find the line after it that reads `smtp_port =` and change it to:

```ini
smtp_port = 2525
```

and that's it.  You should be done.


[1]:https://github.com/PHPMailer/PHPMailer