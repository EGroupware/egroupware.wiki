**step 1:**
Connect to obs machine (stylite@obs.stylite.de)

- cd to relative release directory
<br/>
```
lrwxrwxrwx  1 stylite users     46 Aug  2 15:14 download -> /home/download/stylite-epl/egroupware-epl-16.1/
drwxr-xr-x 40 stylite users   4096 Dec  8 11:49 egroupware/11111111
-rw-r--r--  1 stylite users   5735 Jun 27 18:52 mrconfig.diff
lrwxrwxrwx  1 stylite users     18 Aug  2 15:14 obs -> ../obs/stylite-epl/
-rw-r--r--  1 stylite users 389120 Jun 27 15:50 phpfreechat_data_public.tar
-rwxr-xr-x  1 stylite users   2409 Oct 30 10:01 release*
lrwxrwxrwx  1 stylite users     30 Jun 27 15:52 server:eGroupWare:trunk -> ../obs/server:eGroupWare:trunk/
```

Checkout script: 
 
  run checkout-build-script.php -h //for usage

```
Usage: ./checkout-build-archives.php [-h|--help] [-v|--verbose] [options, ...]

options and their defaults:
--packagename         egroupware-epl
--version             16.1
--packaging           20161208
--branch              master
--tag                 $version.$packaging
--checkoutdir         /home/stylite/epl-16.1/egroupware
--egw_buildroot       /tmp/build_root/epl_16.1_buildroot
--sourcedir           /home/download/stylite-epl/egroupware-epl-16.1
--extra               {"0":"stylite","1":"esyncpro","2":"archive","contrib":["phpgwapi","etemplate","jdots","phpbrain","wiki","sambaadmin","sitemgr","phpfreechat"]}
--aliasdir            egroupware
--types               ["tar.bz2","tar.gz","zip","all.tar.bz2"]
--all-add             ["contrib","/home/stylite/epl-16.1/phpfreechat_data_public.tar"]
--svn                 /usr/bin/svn
--tar                 /bin/tar
--mv                  /usr/bin/mv
--rm                  /usr/bin/rm
--zip                 /usr/bin/zip
--bzip2               /usr/bin/bzip2
--clamscan            /usr/bin/clamscan
--freshclam           /usr/bin/freshclam
--git                 /usr/bin/git
--mr                  /usr/bin/mr
--gpg                 /usr/bin/gpg
--editor              /usr/bin/vi
--rsync               /usr/bin/rsync --progress -e ssh --exclude "*-stylite-*" --exclude "*-esyncpro-*"
--composer            /home/stylite/bin/composer.phar install --ignore-platform-reqs --no-dev
--after-checkout      rm -rf */source */templates/*/source
--packager            build@stylite.de
--obs                 /home/stylite/obs/stylite-epl
--obs_package_alias   
--changelog           
--changelog_packager  Ralf Becker <rb@stylite.de>
--editchangelog       * 
--upload              $sourcedir/*egroupware-epl{,-contrib}-$version.$packaging*
--copychangelog       $sourcedir/README
--skip                []
--run                 ["checkout","editchangelog","tag","copy","virusscan","create","sign","obs","copychangelog"]
--patchCmd            # run cmd after copy eg. "cd $egw_buildroot; patch -p1 /path/to/patch"
--github_user         [username]
--github_token        git tocken
```

**step 2:**
run the build script

```
```

***rebuild same version/changelog package:***
<br/>
remove svn tags:
```
svn remove -m 'delete tag to recreate it' svn+ssh://stylite@dev.egroupware.org/stylite/tags/14.3.20151028
svn remove -m 'delete tag to recreate it' svn+ssh://svn@dev.egroupware.org/egroupware/tags/14.3.20151028
```
rerun checkout-build-archives, without doing changelog
```./checkout-build-archives.php --skip editsvnchangelog```


**step 3:**
Testing packages

**step 4:**
Release

./release [--packaging <other date>]


** trouble shooting **
a single package fails (red on status page): click on it and at "trigger rebuild" at the end of the new page, should fix it
nothing works:
check https://build.opensuse.org/ is running, otherwise you have to wait
if build.opensuse.org is running, restart our obs-service: ```sudo bash /root/restart_obs.sh```
still fails reboot obs server