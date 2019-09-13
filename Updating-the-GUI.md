If a change is made to the GUI, extra steps must be performed to make sure the GUI runs on startup again.

1. Remove the existing GUI files:

```
cd ~
rm -rf webserver/
```

2. Download new GUI files using the method described in [Pushing files to the Pi](#pushing-files-to-the-pi) or by regaining internet connection and then pulling them from Github.

3. Make sure the folder structure is as follows: `~/webserver/app.py`

4. Set the permissions of the server start script:

```
chown pi webserver/app.py
chmod +x webserver/app.py
```

5. Reboot Pi.

6. If changes have been made to the underlying SCUTE library, make sure to [update that too](updating-scute).