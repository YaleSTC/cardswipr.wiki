This page is a crowdsourced list of devices that have / haven't worked for people at Yale. This is not a Yale official endorsement. Use these recommendations at your own risk (but we tried to make them the best we could!).

Already know you want one? Just get one of these:
- <img src="https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/ProxCardReader.jpg" alt="Example Prox Card Reader" height="30px"> Prox Card Reader
  - (needs configuration: [[RFIdeas PCProx Configuration]])
  - `~$150`
  - Search [SciQuest](https://solutions.sciquest.com/apps/Router/ExternalAuth/NetId?OrgName=Yale) for "9358455"
- <img src="https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/MagstripeReader.jpg" alt="Example Magstripe Reader" height="30px"> Magstripe Card Reader
  - `~$65`
  - Search [SciQuest](https://solutions.sciquest.com/apps/Router/ExternalAuth/NetId?OrgName=Yale) for "6634063"

## Prox Card Reader Devices
<img src="https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/ProxCardReader.jpg" alt="Example Prox Card Reader" width="200px">

Yale's IDs are [proximity cards](http://en.wikipedia.org/wiki/Proximity_card), which allow you to tap the ID instead of swipe.
#### RFIdeas PCProx

##### [RFIdeas PCProx Configuration Settings](RFIdeas PCProx Configuration)

Must be [configured](RFIdeas PCProx Configuration) once on a Windows computer, but can be used on any computer after that.

```
~$150
SciQuest Part Number: 15612860
rfideas.com
```

## Magstripe Reader Devices
Yale IDs have a [magnetic stripe](http://en.wikipedia.org/wiki/Magnetic_stripe_card) on them, which allows you to swipe the card.
<img src="https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/MagstripeReader.jpg" alt="Example Magstripe Reader" width="200px">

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
<img src="https://github.com/YaleSTC/cardswipr/raw/master/READMEImages/OTGCable.jpg" alt="Example OTG Adapter" width="200px">

The devices above may work with a USB to Phone Adapter (OTG).
- Android devices tend to have these easily available online.
- Apple devices may work with a "camera connection kit", although this is untested. [ref](http://www.theipadguide.com/faq/can-i-use-usb-keyboard-ipad)
 - Keeping in mind that newer Apple mobile hardware would require a [USB-to-Lightning adapter](http://www.apple.com/shop/product/MD821AM/A/lightning-to-usb-camera-adapter)

Casey Watts has successfully used [this adapter](http://www.amazon.com/TruWire-OTG-cable-Galaxy-Note/dp/B00JPHFA2C/ref=sr_1_7?ie=UTF8&qid=1414009566&sr=8-7&keywords=otg+galaxy+s5) with both prox and magstripe readers.

#### Bluetooth
I've heard there's a (much more expensive) bluetooth device for each of these (magstripe/prox) that can do the same sort of thing. I just haven't found any devices that just attach directly to an iPad (like the one Sam and Lynn are using) and produce keyboard input without an SDK, but I hope those exist.

### Things That Won't Work
#### Square
Square won't work with CardSwipr.

To use a Square device you would have to have their proprietary audio decoder (it goes in the audio jack!). CardSwipr depends on these devices providing keyboard input to work. If you'd like to see how complex the decoder would be, check out [this article](http://www.instructables.com/id/Read-any-magnetic-strip-card-with-a-Square-reader-/).

#### Phone Camera
Phone camera won't work with Yale ID cards.

The barcodes are hidden behind a holographic film, and phone cameras normally aren't strong enough to read these.

#### NFC (in phones)
NFC won't work with Yale ID cards.

Yale ID cards are on 125 kHz which is incompatible with phones' NFC readers (which operate at 13.56 Mhz )