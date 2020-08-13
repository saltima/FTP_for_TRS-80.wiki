Follow the [layout](https://github.com/saltima/FTP_for_TRS-80/blob/master/layout.pdf) to get your parts together. 

Then edit [sdFTPserver-trs80.ino](https://github.com/saltima/FTP_for_TRS-80/blob/master/sdFTPserver-trs80.ino) to set your wifi credentials then upload to your Wemos.

You will then need to type out the [basic code](https://github.com/saltima/FTP_for_TRS-80/blob/master/COSD.BA) on the TRS-80.

When you are ready and the Oled screen displays "waiting .. / Device IP" run the basic program you just typed out. The program should ask you the name of the document you would like to transfer to the SD card. Type it in UPPER CASE without it's extension.

Wait until activity stops on the Oled screen and the Oled screen displays "waiting .. / Device IP"

The document should now be on the SD card and available for your FTP client to download it to another device. 

You may want to consider [FileZilla](https://filezilla-project.org/). Create a new site setting with user "esp8266" or the user you may have set in the "ino" file. Protocol should be FTP (not SFTP) and encryption should be "plain FTP (insecure)"



