> [Wiki](Home) ▸ [Installation](installation) ▸ **Backup Existing Installation**

Backup An Existing Installation
=======
step 1: backup database
Best practice for backing up your EGroupware instance database is by EGroupware's "Backup and Restore" tools. You can get access to "Backup and Restore" tools either from setup page (see figure1 and figure2) or from Admin app -> backup and Restore in sidebar.

<table>
  <tr>
    <td>
      <img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/backup/figure1.png"/>
    </td>
    <td>
      <img src="https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/backup/figure2.png"/>
    </td>
  </tr>
</table>

step2: backup files
EGroupware stores created/uploaded files including backup files by default under `/var/lib/egroupware/`. You need to back them up in a safe place. This is more important if you are migrating your EGroupware instance from a server to another.<br>
You may check the path of EGroupware's file storage in setup under configuration (see figure3).

![alt text](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/installation/backup/figure3.png "Configuration")
