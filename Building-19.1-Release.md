## Instructions how to build a new 19.1 mentenance release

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
* it will create a tag "19.1.<YYYYmmdd>" (can be changed with --packaging <YYYYmmdd>)
* at one point it needs the root password to update clamav database to virusscan the build-root
* pgp will ask the passphrase for build@egroupware.org key to sign the hashes of the archives
* at last it will ask the Github token of the user doing the upload (can be changed with --github_user <username>)

