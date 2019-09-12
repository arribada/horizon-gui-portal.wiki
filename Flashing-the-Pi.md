To save installing all requirements for the Horizon backend tools and the GUI webserver, an image file is provided in this repository which has all these installed and previous networking setup done.

1. Plug microSD card and reader into your machine.

2. Open Balena Etcher

![](https://raw.githubusercontent.com/arribada/horizon-gui-portal/master/wiki_images/01_etcher.png)

The Balena Etcher is an application which can apply image files to drives (such as the microSD card).

3. Load the downloaded image file.

4. Set the selected drive to the card (this should happen automatically). Use the drive size to work out if the correct drive has been inserted.

![](https://raw.githubusercontent.com/arribada/horizon-gui-portal/master/wiki_images/02_etcher2.png)

5. Press "Flash!" and wait for process to complete.

6. Insert flashed microSD into the Pi.

7. Attach the monitor, ethernet cable and keyboard into Pi **BEFORE** powering it on.

8. Power on the Pi.

9. Enter default login information:

   _Username_: pi

   _Password_: raspberry

10. Verify flash was a success by running command `ls`. Two folders should be present, `webserver` and `tools`. These are the GUI and the Python tools.

## Connecting to your Pi over SSH

Working on the Pi using the keyboard and a monitor can be awkward to set up and time-consuming for minor changes. By enabling SSH, you can connect to the Pi over your network and configure it remotely.

1. Attach the monitor, ethernet cable and keyboard into Pi **BEFORE** powering it on.

2. Power on Pi.

3. Enter default login information:

   _Username_: pi

   _Password_: raspberry

4. Open the Raspberry Pi configuration menu:

```
sudo raspi-config
```

5. Select `Interfacing options`.

6. Navigate to `SSH` and press Enter.

7. Accept changes, finish and reboot the Pi:

```
sudo reboot
```