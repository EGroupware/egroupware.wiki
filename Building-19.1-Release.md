## Instructions how to build a new 19.1 maintenance release

You need a clean 19.1 checkout without any uncommited or unpushed changes! 
```
git clone git@github.com:EGroupware/egroupware.git epl-19.1-checkout
cd epl-19.1-checkout
./install-cli.php
```
For an existing checkout you need to run install-cli twice, as first one fails in composer!
```
./install-cli.php
```
Then you start the build, which will run install-cli.php again
```
doc/rpm-build/checkout-build-archives.php -v
```
* it will determine the changelog based on commit messages and allows to modify it
* it will create a tag ```19.1.<YYYYmmdd>``` (can be changed with ```--packaging <YYYYmmdd>```)
* at one point it needs the root password to update clamav database to virusscan the build-root
* pgp will ask the passphrase for build@egroupware.org key to sign the hashes of the archives
* at last it will ask the Github token of the user doing the upload (can be changed with ```--github_user <username>```)
* the creation of the tag on Github will trigger the build of the Docker image ```egroupware/egroupware:19.1.<YYYYmmdd>``` on Docker Hub: https://cloud.docker.com/u/egroupware/repository/registry-1.docker.io/egroupware/egroupware

After testing the image, it need to be tagged as 19.1 and latest
```
docker pull egroupware/egroupware:19.1.<YYYYmmdd>
docker tag egroupware/egroupware:19.1.<YYYYmmdd> egroupware/egroupware:19.1
docker push egroupware/egroupware:19.1
docker tag egroupware/egroupware:19.1.<YYYYmmdd> egroupware/egroupware:latest
docker push egroupware/egroupware:latest
```

## Building the EPL image
```
cd other/19.1/checkout # use a *different* up-to-date 19.1 checkout
docker pull egroupware/egroupware:19.1.<YYYYmmdd>
cd stylite
docker/build.sh 19.1.<YYYYmmdd>
```
* it will pull the above build DE image
* add epl-functions to it
* tag it as ```quay.io/egroupware/epl:19.1.<YYYYmmdd>```, 19.1 and latest and push it to quay.io

## Build RPM/DEB packages on build.opensuse.org
> This step is not necessary, if there are no changes on the package itself!
