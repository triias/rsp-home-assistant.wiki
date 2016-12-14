To prepare the SD card on a Mac
- use "sdFormatter" to format the SD

- open the disk utility tool of os x and deactivate the SD-card
- Use Terminal and type in:
  sudo dd bs=1m if=/Users/matthiasharing/Desktop/raspianJessie/2016-11-25-raspbian-jessie.img of=/dev/rdisk4

- to fix the ssh problem from a earlier version of the RSP-Setup:
   $ ssh-keygen -R {server.name.com}
   ssh-keygen -R 192.168.0.15


  wget -Nnv https://raw.githubusercontent.com/home-assistant/fabric-home-assistant/master/hass_rpi_installer.sh && bash hass_rpi_installer.sh;