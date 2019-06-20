# Using Origami SMTP with PHP in Development

Origami SMTP can be used with PHP in development.  One of the easiest ways is to use a SMTP library such as [PHPMailer][1].  It can also be used naitively but configuration can be a little harder depending on your operating system.  This guide will cover how to set this up with Windows and Debian based Linux distros.

## Debian Based Systems

PHP uses Sendmail on Linux systems and therefore most settings are ignored in php.ini.  So, to accomplish sending email through SMTP we have to use msmtp, which serves as a substitute for sendmail.

First, install msmtp.

```sh
sudo apt-get install msmtp
```

[1]:https://github.com/PHPMailer/PHPMailer