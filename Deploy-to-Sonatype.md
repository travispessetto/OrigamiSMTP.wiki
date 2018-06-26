# Deploying to Sonatype

Simple as:

```sh
mvn deploy
```

For some reason my key is not working from ~/.m2/settings.xml so I used:

```sh
mvn deploy -Dgpg.passphrase=<passphrase>
```