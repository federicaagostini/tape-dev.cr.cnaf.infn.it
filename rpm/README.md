# Installation guide with RPMs

## Pre requisites

This installation requires you have followed the enrire principal [installation guide](../doc/installation.md).

### RPM

Download the required repofiles

```bash
curl https://baltig.infn.it/cnafsd/storm-tape-authz/-/raw/main/yum.repos.d/nginx.repo -o /etc/yum.repos.d/nginx.repo
curl https://baltig.infn.it/cnafsd/storm-tape-authz/-/raw/main/yum.repos.d/cnafsd-nginx.repo -o /etc/yum.repos.d/cnafsd-nginx.repo
curl https://baltig.infn.it/cnafsd/storm-tape-authz/-/raw/main/yum.repos.d/storm.repo -o /etc/yum.repos.d/storm.repo
curl https://baltig.infn.it/cnafsd/storm-tape-authz/-/raw/main/yum.repos.d/opa.repo -o /etc/yum.repos.d/opa.repo
```

and install the `storm-tape-authz` and `storm-webdav` package with

```bash
dnf update
dnf install storm-tape-authz storm-webdav
```

### Unit

Download the proper unit files

```bash
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/unit/storm-tape.target -o /etc/systemd/system/storm-tape.target
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/unit/storm-tape.service -o /etc/systemd/system/storm-tape.service
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/unit/storm-opa.service -o /etc/systemd/system/storm-opa.service
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/unit/storm-nginx.service -o /etc/systemd/system/storm-nginx.service
```

## Configuration

### NGINX

Download the proper NGINX configuration

```bash
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/nginx/nginx.conf -o /etc/storm/nginx/nginx.conf
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/nginx/mime.types -o /etc/storm/nginx/mime.types
mkdir /etc/storm/nginx/conf.d
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/nginx/storm.conf -o /etc/storm/nginx/conf.d/storm.conf
```

Add a symlink to the `htpasswd` file created during the main installation

```bash
ln -s /etc/storm/tape-dev.cr.cnaf.infn.it/nginx/htpasswd /etc/storm/nginx/htpasswd
```

### StoRM Tape

Download the proper Storm Tape configuration (shared with OPA)

```bash
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/storm-tape/storm-tape.conf -o /etc/storm/storm-tape.conf
```

### StoRM WebDAV

#### Certificate for TLS

Copy the certificate/key from the one deployed with the main installation and set the proper permissions for the `storm` user

```bash
mkdir -p /etc/grid-security/storm-webdav
cp /etc/storm/hostcert.pem /etc/grid-security/storm-webdav/hostcert.pem
cp /etc/storm/hostkey.pem /etc/grid-security/storm-webdav/hostkey.pem
chown -R storm:storm /etc/grid-security/storm-webdav
```

#### SA permissions

Modify the Storage Area permissions such that the `storm` group can write into the SAs

```bash
chown -R almalinux:storm /storage/disk
chown -R almalinux:storm /storage/tape
chmod -R 775 /storage/disk
chmod -R 775 /storage/tape
```

#### Configuration

Add a symlink to the StoRM WebDAV necessary files

```bash
ln -s /etc/storm/tape-dev.cr.cnaf.infn.it/storm-webdav/application-issuers.yml /etc/storm/webdav/config/application-issuers.yml
ln -s /etc/storm/tape-dev.cr.cnaf.infn.it/storm-webdav/application-policies.yml /etc/storm/webdav/config/application-policies.yml
ln -s /etc/storm/tape-dev.cr.cnaf.infn.it/storm-webdav/wlcg-tape-rest-api.json /etc/storm/webdav/wlcg-tape-rest-api.json
```

Download the proper SA configurations

```bash
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/storm-webdav/dteam.properties -o /etc/storm/webdav/sa.d/dteam.properties
curl https://raw.githubusercontent.com/federicaagostini/tape-dev.cr.cnaf.infn.it/refs/heads/main/rpm/storm-webdav/test.vo.properties -o /etc/storm/webdav/sa.d/test.vo.properties
```

Modify the following environment variables to the unit file `/etc/systemd/system/storm-webdav.service.d/storm-webdav.conf ` (below the _Service_ section)

```bash
Environment="STORM_WEBDAV_JVM_OPTS=-Xms2048m -Xmx2048m -Dspring.profiles.active=policies,issuers"
Environment="STORM_WEBDAV_HOSTNAME_0=tape-dev.cr.cnaf.infn.it"
Environment="STORM_WEBDAV_HTTPS_PORT=8444"
Environment="STORM_WEBDAV_AUTHZ_SERVER_ENABLE=true"
Environment="STORM_WEBDAV_AUTHZ_SERVER_ISSUER=https://tape-dev.cr.cnaf.infn.it:8444"
Environment="STORM_WEBDAV_REQUIRE_CLIENT_CERT=false"
```

and add in the same file the secrets you have saved into `/etc/storm/tape-dev.cr.cnaf.infn.it/storm-webdav/webdav-secrets`.

## Run

In order for NGINX to make callout to OPA and StoRM Tape, please disable the SELinux policy

```bash
setsebool -P httpd_can_network_connect on
```

Enable the `storm-tape-authz` target file, which will start all the required services with

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now storm-tape.target
```