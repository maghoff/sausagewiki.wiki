To make a backup of a Sausagewiki instance, you only need to make a copy of the database file in question. (For example `/var/lib/sausagewiki/sausagewiki.db`)

However, SQLite is [not immune to corruption](https://www.sqlite.org/howtocorrupt.html#_backup_or_restore_while_a_transaction_is_active) due to changes happening while copying the database file. For now, it is therefore recommended that you _terminate_ Sausagewiki before making a backup (but see [issue #48](https://github.com/maghoff/sausagewiki/issues/48)).

If you don't have a working backup system already, a simple scheme could be implemented with `logrotate`. Create `/etc/logrotate-sausagewiki.conf`:

```
compress
compresscmd /usr/bin/xz
uncompresscmd /usr/bin/unxz
compressext .xz

/var/lib/sausagewiki/sausagewiki.db {
    copy
    rotate 7
    daily
    olddir /var/lib/sausagewiki-backup
    dateext
    extension .db

    prerotate
        /bin/systemctl stop sausagewiki
    endscript

    postrotate
        /bin/systemctl start sausagewiki
    endscript
}
```

Logrotate is picky about the file mode of the conf file: `chmod 644 /etc/logrotate-sausagewiki.conf`

And it will not create missing directories: `mkdir /var/lib/sausagewiki-backup`

At this point it is worth manually invoking logrotate with the verbose flag to see that it works: `/usr/sbin/logrotate -v -s /var/lib/logrotate-sausagewiki.status /etc/logrotate-sausagewiki.conf`.

Assuming everything went well, you are now ready to add it to crontab (with `crontab -e`):

```
00 02 * * * /usr/sbin/logrotate -s /var/lib/logrotate-sausagewiki.status /etc/logrotate-sausagewiki.conf
```
