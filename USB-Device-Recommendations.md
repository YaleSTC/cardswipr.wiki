- Recommended Prox Card = `~$150 - Gov Connection Item #9358455 - rfideas.com` (needs configuration)
- Recommended Magstripe Card = `pending`

## Prox Card Reader Devices
Yale's IDs are also [proximity card](http://en.wikipedia.org/wiki/Proximity_card), which allow you to tap the ID instead of swipe.
#### RFIdeas PCProx
Must be configured once on a Windows machine, but can be used on any computer.

```
~$150
Gov Connection Item #9358455
rfideas.com
```

By default it only returns the last 5 digits, but Yale uses all 10 digits on the ID card. The RFIdeas software from their website enables you to configure the device. The configuration is stored directly on the card reader device, so once done you never have to do it again. Once configured, the device works on any computer via plug and play - it works like a keyboard input, you can test it out in Word or Excel.

![Configuration Settings](https://github.com/YaleSTC/cardswipr/blob/master/READMEImages/ProxCardConfiguration.png)

------

## Magstripe Reader Devices
Yale IDs have a [magnetic stripe](http://en.wikipedia.org/wiki/Magnetic_stripe_card) on them, which allows you to swipe the card.

#### IDTech
This brand worked for us!
```
~$50
ID Tech MiniMag 2 USB Interface, Keyboard Emulation, 3-Track, Black
SciQuest Item #: 7506442
```

#### Magtek
This brand didn't work for us