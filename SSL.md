> _This wiki contains instructions on how to build __preconfigured production Artifactory and PostgreSQL container images__._
>
> _Before you begin, ensure that you have the following:_
> * _Pull __[JFrog Artifactory OSS](https://epwt-www.mybluemix.net/software/support/trial/cst/programwebsite.wss?siteId=1265&h=null&p=null)__ from __IBM Z Curated Container Registry__. `docker pull icr.io/ibmz/jfrog-artifactory-oss:<version>`_
> * _Pull __[PostgreSQL](https://epwt-www.mybluemix.net/software/support/trial/cst/programwebsite.wss?siteId=1244&h=null&p=null)__ from __IBM Z Curated Container Registry__. `docker pull icr.io/ibmz/postgres:<version>`_
> * ___x509 SSL Certificate and Key file__ for your zCX instance. __ENSURE THAT THESE FILES ARE IN PEM FORMAT__._
> * _If you are using an __Interal SSL Certificate__ or a __Self-Signed SSL Certificate__ for your zCX instance, you will need to acquire a copy of the __CA Root Certificate__ that corresponds to your SSL Certificate and Key file. __ENSURE THAT THIS FILE IS IN PEM FORMAT__._

> _If you need help formatting SSL certificates see this __[guide](https://www.ryadel.com/en/openssl-convert-ssl-certificates-pem-crt-cer-pfx-p12-linux-windows/)__._

&nbsp;

# Build Preconfigured PostgreSQL Image

* Get template files for building preconfigured PostgreSQL image on to your zCX appliance __[here](../tree/master/fully-configured-production-images/postgres)__. 
> _You may need to use FTP to get them on to your zCX instance._

__FTP:__
```console
$ cd <path to place where you downloaded these files to your workstation>
$ ls
build.sh              docker-entrypoint.sh*  key.pem.placeholder
cert.pem.placeholder  Dockerfile             postgresql.conf
$ sftp -o Port=8022 <your username>@<host/ip of your zCX instance>
<your username>@<host/ip of your zCX instance>'s password:
Connected to <your username>@<host/ip of your zCX instance>.
s    cd <wherever you want to put the files on zCX>
s    put *
...
<output that indicates that files are being copied to your zCX instance>
...
s    exit

$
```

* Replace `cert.pem.placeholder` with your __SSL Certificate File__ and name it `cert.pem`.
* Replace `key.pem.placeholder` with your __SSL Certificate Key File__ and name it `key.pem`.

* Fill the `<version>` placeholder in `Dockerfile` and `build.sh` with the version number for the version of PostgreSQL that you are using.

* Feel free to customize `postgresql.conf` or add other resources that may be needed for your PostgreSQL container.

* Build your fully configured PostgreSQL image 

```console
$ ./build.sh
```

* Run your production PostgreSQL container
> _Note that the __ONLY__ difference here is that we are now referencing the `icr.io/ibmz/postgres:<version>-full-prod` image that you just built instead of `icr.io/ibmz/postgres:<version>`._
```console
$ docker run --name <arbitrary container name> --user postgres -d --restart always -p 5432:5432 \
>            -v <persistent postgresql storage volume nfs or local>:/var/lib/postgresql/data \
>            -e POSTGRES_USER=artifactory \
>            -e POSTGRES_PASSWORD=<password>  \
>            icr.io/ibmz/postgres:<version>-full-prod
```

&nbsp;

# Build Preconfigured Artifactory Image

* Get template files for building a preconfigured Artifactory image on to your zCX instance __[here](../tree/master/fully-configured-production-images/artifactory)__. _(You may need to use FTP to get them on to your zCX instance)_

__FTP:__
```console
$ cd <path to place where you downloaded these files to your workstation>
$ ls
build.sh              Dockerfile           root.crt.placeholder
cert.pem.placeholder  key.pem.placeholder  server.xml
$ sftp -o Port=8022 <your username>@<host/ip of your zCX instance>
<your username>@<host/ip of your zCX instance>'s password:
Connected to <your username>@<host/ip of your zCX instance>.
s    cd <wherever you want to put the files on zCX>
s    put *
...
<output that indicates that files are being copied to your zCX instance>
...
s    exit

$
```

* Replace `cert.pem.placeholder` with your __SSL Certificate File__ and name it `cert.pem`.
* Replace `key.pem.placeholder` with your __SSL Certificate Key File__ and name it `key.pem`.
* Replace `root.crt.placeholder` with your __CA Root Certificate File__ and name it `root.crt`.

> ⚠️ _If you are __NOT__ using either an __Internal SSL Certificate__ or a __Self-Signed SSL Certificate__, you can just remove the following code in the __Dockerfile__ that handles copying `root.crt` into the container:_
> ```dockerfile
> 11  RUN mkdir .postgresql
> 12  COPY root.crt .postgresql/
> ```

* Fill the `<version>` placeholder in `Dockerfile` and `build.sh` with the version number for the version of Artifactory that you are using.

* Feel free to customize `server.xml` or add other resources that may be needed for your Artifactory container in the Dockerfile.

* Build your fully configured Artifactory image.

```console
$ ./build.sh
```

* Run your production Artifactory container.
> _Note that the __ONLY__ difference here is that we are now referencing the `icr.io/ibmz/jfrog-artifactory-oss:<version>-full-prod` image that you just built instead of `icr.io/ibmz/jfrog-artifactory-oss:<version>`_
```console
$ docker run --name <arbitrary container name> -d --restart always -p 8443:8443 \
>            -v <persistent artifactory storage volume nfs or local>:/var/opt/jfrog/artifactory \
>            -e DB_TYPE=postgresql \
>            -e DB_USER=artifactory \
>            -e DB_PASSWORD=<password> \
>            -e DB_URL="jdbc:postgresql://<host/ip where postgresql database is hosted>:<port>/artifactory?ssl=true&sslmode=verify-full" \
>            icr.io/ibmz/jfrog-artifactory-oss:<version>-full-prod
```
