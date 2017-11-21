This is a cook-book for setting up a system install of Sausagewiki with systemd on a Linux system. Many alternative configurations could be achieved by tweaking these instructions, for example running multiple instances simultaneously or running Sausagewiki as a "normal" user.

 1. Download [a prebuilt binary](https://github.com/maghoff/sausagewiki/releases/latest), decompress it with `xz -d sausagewiki.xz` and put it into `/usr/local/bin/`. Execute `chmod a+x /usr/local/bin/sausagewiki`.

 2. Create a system user and group: `useradd -r sausagewiki`

 3. `mkdir /var/lib/sausagewiki && chown sausagewiki:sausagewiki /var/lib/sausagewiki`

 4. Create a systemd service file as `/etc/systemd/system/sausagewiki.service`:
    ```
    [Unit]
    Description=Sausagewiki
    Requires=
    After=

    [Service]
    Restart=always
    ExecStart=/usr/local/bin/sausagewiki -p 7777 /var/lib/sausagewiki/sausagewiki.db
    User=sausagewiki
    Group=sausagewiki

    [Install]
    WantedBy=default.target
    ```

 5. `systemctl enable sausagewiki`

 6. `systemctl start sausagewiki`

 7. At this point Sausagewiki should be running and accessible at <http://localhost:7777/> locally. More likely than not, you'll want to set up a reverse proxy in front of Sausagewiki, for example to get HTTPS. If you are using nginx, a `location` section such as the following will do the trick:

    ```
    location /wiki {
        proxy_pass http://127.0.0.1:7777/;
        proxy_http_version 1.1;
    }
    ```
