Also see our [USB Device Recommendations](USB Device Recommendations)

By default it only returns the last 5 digits, but Yale uses all 10 digits on the ID card. The RFIdeas software from their website enables you to configure the device. The configuration is stored directly on the card reader device, so once done you never have to do it again. Once configured, the device works on any computer via plug and play - it works like a keyboard input, you can test it out in Word or Excel. There are two versions of the software currently, you should just use the newer one.

1. Download and open the pcProxConfig Configuration Utility (latest version is 5.2.33 - May 21, 2018) 
2. Plug reader into the PC and click `Connect` on Config Utility
2. Set Data Format or Extended settings (depending on your model) according to the first screenshot
  - FAC digits = `5`
  - ID digits = `5`
3. Remove the default delimiter; there should be no delimiter between the FAC and ID digits. Use one of the following options depending on your reader model / utility version
  - A. Select the `Delimiters` Tab – select `FAC / ID delimiter`, the virtual keyboard appears, unselect `Shift` and `:`, then select `<None>` at the bottom.
  - B. Select `F01`/`FAC` and click `Clear` below the keyboard icon, then select `F02`/`ID` and click `Clear` below the keyboard icon.
4. Click `Write Settings` which will send these configuration settings to the reader
5. Test swipe within configuration utility and make sure the `Output test area` (green box at the bottom) shows output in the format `FFFFFIIIII` e.g. 0001155523 - The first 5 digits are the FAC digits, the second 5 digits are the ID digits with no delimiter between them.
6. Test swipe with an event (existing or create a new one) in Cardswipr <https://cardswipr.yale.edu/>
7. If it works, you can click `Disconnect` and close the Configuration Utility. 
If it does not work, click `Device` > `Reset to Factory Defaults` and follow the instructions again, or contact support at RFIDeas.com.

## New Software Configuration Settings
Your software should look like this.

### Configuration Settings Screenshot
![Configuration Settings](https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/pcProx%201.JPG)

### Delimiter Settings Screenshots
![Delimiter Settings](https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/pcProx%202.JPG)

![Delimiter Settings](https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/pcProx%203.JPG)

![Delimiter Settings](https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/pcProx%204.JPG)

## Old Software Configuration Settings
If your software looks like this you should probably update to the newer version.

![Configuration Settings](https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/ProxCardConfiguration.png)

![Delimiter Settings](https://github.com/YaleSTC/cardswipr/blob/master/READMEImages/ProxCardReaderDelimeterSettings.jpg)
