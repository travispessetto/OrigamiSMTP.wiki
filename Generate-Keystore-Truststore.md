# Generating a Keystore and TrustStore

At times the included certificates may become invalid because of the date.  There will be a need to regenerate them.  Here is how to create a new one.

## Required Software

1. [XCA][1]
2. Java JDK (this is where keytool is)


[1]: https://sourceforge.net/projects/xca/

## Steps

### XCA Steps

1.  Open XCA and create new database if you do not have one
2.  Generate new Origami SMTP root certificate
3.  Generate a new certificate for localhost signed by Origami SMTP root certificate
4.  Click on certificate under the Origami SMTP root certifcate
5.  Export as a PKCS\#12 chain (I use password as the password)

### Keytool steps

#### Import PCKS\#12 into a JKS

The following command will import the certificate chain

```bat
"%JAVA_HOME%\bin\keytool.exe" -importkeystore -srckeystore certs\Origami_SMTP_Server.pem -srcstoretype pkcs12 -destkeystore keys -deststoretype JKS
```

The code expects "password" (without quotes) to be used as the password.  So, enter that when prompted.

## Creating the Truststore

Make sure the root CA certificate is exported and run the following command:

```bat
"%JAVA_HOME%\bin\keytool.exe" -import -file certs\CA\Origami_CA.crt -alias -OrigamiSMTPCA -keystore truststore
```
