This page is a crowdsourced list of devices that have / haven't worked for people at Yale. This is not a Yale official endorsement. Use these recommendations at your own risk (but we tried to make them the best we could!).

Already know you want one? Just get one of these:
- Recommended Prox Card (needs configuration, see below) = `~$150` - Search [SciQuest](https://solutions.sciquest.com/apps/Router/ExternalAuth/NetId?OrgName=Yale) for "9358455"
- Recommended Magstripe Card = `~$165` - Search [SciQuest](https://solutions.sciquest.com/apps/Router/ExternalAuth/NetId?OrgName=Yale) for "6634063"

## Prox Card Reader Devices
Yale's IDs are [proximity cards](http://en.wikipedia.org/wiki/Proximity_card), which allow you to tap the ID instead of swipe.
#### RFIdeas PCProx
Must be configured once on a Windows machine, but can be used on any computer.

```
~$150
SciQuest Part Number: 15612860
rfideas.com
```

By default it only returns the last 5 digits, but Yale uses all 10 digits on the ID card. The RFIdeas software from their website enables you to configure the device. The configuration is stored directly on the card reader device, so once done you never have to do it again. Once configured, the device works on any computer via plug and play - it works like a keyboard input, you can test it out in Word or Excel.

```
Select the “Delimiters” Tab – select “FAC / ID delimiter”, the virtual keyboard appears, un select Shift and :, then select “<None>” at the bottom – write to the device.  I am not sure the second unselecting shift/: on the keyboard is necessary, but that’s what I did.
```

Configuration Settings for the new version of the software

![Configuration Settings](https://github.com/YaleSTC/cardswipr/blob/master/READMEImages/ProxCardReaderDelimeterSettings.jpg)

------

## Magstripe Reader Devices
Yale IDs have a [magnetic stripe](http://en.wikipedia.org/wiki/Magnetic_stripe_card) on them, which allows you to swipe the card.

#### IDTech Omni™, Barcode & MagStripe Reader 
Omni™, Barcode & MagStripe Reader works the best of the magstripe readers tested.

```
~$65
IDTech Omni™, Barcode & MagStripe Reader 
SciQuest Part Number: 6634063
```

#### IDTech MiniMag
This model works only intermittently. Sometimes it scans the barcode twice, which the software can't process properly.

```
~$50
ID Tech MiniMag 2 USB Interface, Keyboard Emulation, 3-Track, Black
SciQuest Part Number: 7506442
```

#### Magtek
This brand didn't work for us

## Mobile Devices
#### USB to Phone Adapter (OTG)
The devices above may work with a USB to Phone Adapter (OTG).
- Android devices tend to have these easily available online.
- Apple devices may work with a "camera connection kit", although this is untested.

Casey Watts has successfully used [this adapter](http://www.amazon.com/TruWire-OTG-cable-Galaxy-Note/dp/B00JPHFA2C/ref=sr_1_7?ie=UTF8&qid=1414009566&sr=8-7&keywords=otg+galaxy+s5) with both prox and magstripe readers.

#### Bluetooth
I've heard there's a (much more expensive) bluetooth device for each of these (magstripe/prox) that can do the same sort of thing. I just haven't found any devices that just attach directly to an iPad (like the one Sam and Lynn are using) and produce keyboard input without an SDK, but I hope those exist.

#### Square
Square won't work with this software.

To use a Square device you would have to have their proprietary audio decoder (it goes in the audio jack!). CardSwipr depends on these devices providing keyboard input to work. If you'd like to see how complex the decoder would be, check out 0this article](http://www.instructables.com/id/Read-any-magnetic-strip-card-with-a-Square-reader-/).