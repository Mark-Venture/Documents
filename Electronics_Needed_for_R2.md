Note: I am still updating and adding to this list.  it has most of the main parts, but not all.  [My Wiring Diagram](https://github.com/Mark-Venture/Documents/blob/main/Downloads/Astromech%20Wiring%20Schematic.pdf) 


The following is a list of the electronics you’ll need when making an R2 D2 from the Mr. Baddeley files. This list contains DroidLink and Non-DroidLink related parts.  Feel free to purchase from your preferred retailer as needed.  

# **Parts for DroidLink**:

Note: due to some supply issues, alternatives are listed here, of the preferred parts are not available.   When it comes to DroidLink Slave and DFPlayer it doesn’t hurt to order extra.  For the master, it’s nice to have a backup.

***Important: Because not all ESP32’s are the same, these exact models/parts are required for DroidLink to work.***  

## DroidLink Master:
It is an ESP32-S3 N16R8 Development board and Expansion/Breakout Board.  The parts are as follows:   

_Important Note: Recently Amazon has been shipping models that use an external antenna when ordering the preferred Meshnology ESP32S3 N16R8, therefore you should order using the Alternative option link.  ESP32S3's that have an external antenna port have been problematic. Be sure to get one that does NOT have a port for external antenna!!  and the Freenove Breakout is most compatible, especially if you get an ESP32S3 N16R8 with an external antenna port._

* alternative (CURRENTLY RECOMENDED)  is:  [LUIRAY ESP32-S3-DevKitC-1 Board, 1-Pack WROOM-1-N16R8 ESP32-S3 Development Board with WiFi and Bluetooth 5.0](https://a.co/d/0f3qa6Uq)

OR

* original suggestion: [Meshnology ESP32-S3](https://a.co/d/0iwS0lk4)    

**Expansion Board Options:** 

* alternative (CURRENTLY RECOMENDED)  is: [Freenove Breakout Board for ESP32 / ESP32-S3 WROVER WROOM](https://a.co/d/0g1QBTRy) Compatible with most every ESP32-S3 N16R8, including those that DO have a port for an external Antenna.  Please note, the ESP-S3 N16R8 will “hang over” the socket on this breakout board.  Center the ESP32 on the socket so that you have one set of exposed pins at the top, and one set at the bottom.  This will align the ESP32 properly.

OR
  
* [Meshnology N40 \- ESP32 Expansion Board](https://a.co/d/0heCsPTG)  <-- Most compatible if you have a Meshnology ESP32-S3 N16R8, or an ESP32-S3 N16R8 that **does NOT have** a port for an external Antenna.   **Some have had issues when using the Meshnology Expansion boards** especially if their ESP32-S3 N16R8 has an external antenna port.  To be safe use the Freenove board. 
  * If it is out of stock an alternate source is: [Direct form manufacturer](https://meshnology.com/products/n40-esp32-expansion-board-for-esp32-esp32-s3-core-modules)   

NOTE: its always a good idea to order more than 1 ESP32 and 1 Expansion board, to have spares just in case... 


## **DroidLink Display**:  
It is a [Waveshare ESP32-S3 2.06inch AMOLED w/400mAh Battery](https://a.co/d/01TigaiF)   Please check the listing you order from, as this is also available without battery from some sellers\!  You must have a battery.  

* Alternate higher capacity Battery [DC 3.7V 900mAh 803035 Battery with JST 1.25mm connector](https://a.co/d/0bbDGhk2)  
* [Waveshare ESP32-S3 Amoled 2.06inch 900mAh case back](https://makerworld.com/en/models/2763002-waveshare-esp32-s3-amoled-2-06-900mah-case#profileId-3067793) REQUIRED only if you wish to use the 900mAh battery. 

## **DroidLink Slave/Node**:  
It is an ESP32-DevKitC-32 w/Expansion board Or ESP32 C3 Super Mini

*  ESP32-DevKitC ->  [AITRIP 2 Sets ESP-WROOM-32 \*WITH\* Expansion Board](https://a.co/d/0aBikVDW)  
   * Alternate board: [AITRIP ESP-WROOM-32 \*WITHOUT\*  Expansion Board](https://a.co/d/03f9A5iy)  
   * Alternate expansion board:  [AITRIP  ESP-WROOM-32 Expansion Board only](https://a.co/d/0dhr2P1q)

* ESP32-C3 Mini -> [AITRIP 2 Sets ESP32-C3 MINI Development Board with Expansion Board](https://a.co/d/0j6ziKZg)
  * Alternate ESP32-C3 Mini w/Breakout [3pcs ESP32-C3 MINI Development Board ESP32 C3 Super Mini Development Board](https://a.co/d/0275RgFB)

 NOTE: The ESP32-C3 Mini has a smaller antenna, some have described communication issues when using the C3 Mini. Therefore the ESP32-DevKitC-32 is the preferred option. 
 
 NOTE: These are available as multi packs which is the preferred way to order so that you have enough for your setup, and an extra or two. 

## **RC Remote**:  
HotRC DS-650 is currently the only one supported.   These are needed if you want to drive or pilot your droid around.  **You’ll need two**, one to control the Drive motors and the other to control the Dome as well as give you more buttons to trigger actions. 

NOTE: Pay attention when you order.  Many packages include the HotRC F-06A PWM receivers, those receivers cannot be used with DroidLink. *HotRC SBUS-A receivers which are required must be purchased separately.*

* [HotRC DS-650 Remote Controller](https://a.co/d/082LogKp) (order 2):   This does come with the F-06A and is the only way to order from Amazon. Unfortunately the F-06A doesn't work for DroidLink.
* [HotRC S-BUS-A Receivers](https://tinyurl.com/5n8zxvvd) (order 2): this is the required receiver for DroidLink.  Note, this is not available from Amazon.  AliExpress is the only source we found so far, and you might try on Ebay.   NOTE: there are various listings on AliExpress at different prices, please make sure you order HotRC **SBUS-A** receivers.

  **NOTE: If you can't order the SBUS-A Receivers from AliExpress, or need them faster than they can come to China,  reach out to Fred via email to  Droidlink77@gmail.com   as he has been keeping some on hand.**  

## **DFPlayer Mini MP3 Player**:   
The DFPlayer board is used to play back the droid sounds. 

* [DFPlayer Mini MP3 Player for Arduino/ESP32](https://a.co/d/03fNwlU8)  (Single)  
  * If out of stock, alternate source is [5PC Mini MP3 Module](https://a.co/d/0akwmUBJ)  This often is the same price as a single, but includes 5.  Having extras is not a bad thing.     
* MicroSD card.   Up to 32gig card can be used, but must be formatted as FAT32, not ExFat or NTFS.  DFPlayer does not work with cards greater than 32Gig.

When Mounting your DFPlayer,  be mindful of placement.  Too close to certain components can increase interference, and extra clicking and other unwanted sounds. For example, Keep the DFPlayer away from SBUS-A receivers and Syren10 Dome Motor controller. 
    
NOTE: For speakers, see “Optional Parts” section below for info.   If using the DFPlayer Carrier board and an amplifier, you will also likely need a 3.5mm male to 3.5mm male cable.  (aka 1/4" male to 1/4" male) 

## **DFPlayer Mini Carrier**:   
Optional but highly recomended as it makes connecting the DFPlayer easier and neater with the DroidLink Master.   The DFPlayer Mini Carrier allows you to run a single 3Pin wire from the DroidLink Master to the DFPlayer carrier.  No need to mess with individual wires and connections.  Plus it mounts nicely to the MCU. 

* Contact  [Droidlink77@gmail.com](mailto:Droidlink77@gmail.com) for availability and price.

# **Non-DroidLink R2 Parts**:  

## **Amplifier**:  
* [ZK-1002T 100W+100W Bluetooth Amplifier Board](https://a.co/d/04iiWMWC)  \- Recommended to enjoy louder and cleaner sound, with easy adjustability form your droid.  You’ll also need a cable to connect to the DFPlayer.   NOTE: if you are attending Con’s or using your droid in loud places, the amplifier is highly recommended.   If you are just “at home” then an amplifier may not be necessary.
* [Ground Loop Isolator](https://a.co/d/0iq2j0jt)  Suggested when you are using an amp, to eliminiate some hum or noise.

  NOTE: the DFPlayer does have a 3watt Amplifier built in, while its ok for in your house,  its not loud when you take your Astromech outside or a crowded convention. That is why an amplifier is suggested.  

## **Speakers**:
(depending on the size of your speaker, you may require custom mounts)

* [Pyle PL32BL (Pair)](https://a.co/d/0fPfsmun) While sold as a pair, a single speaker can be used, just connect/mount 1 speaker to DFPlayer.
  * PL32BL speaker mount -> https://makerworld.com/en/models/2692245-r2d2-mk4c-3-5-speaker#profileId-2983258    or https://makerworld.com/en/models/2813776-r2-d2-mk4-side-speaker-mount#profileId-3132383

* Alternate option if you are not using an amplifier:  [Visaton FRS8-4 3.3" Full-Range Speaker](https://a.co/d/02sfUU9x)  A single speaker can be directly connected to the DFPlayer board. No mounts exist, you must make your own.


## **Dome Motor**:
If you want your Dome to spin, you'll need a motor to move it, any **ONE** of the following is suitable: 

* [Greartisan DC 12V 300RPM Gear Motor High Torque motor wtih 37mm shaft](https://a.co/d/0aT2ZXKj)  
* [Pololu 37d motor 30:1 330rpm WITH Encoder Item #4752](https://www.pololu.com/product/4752) Note: Encoder isn't currently used by DroidLink, but it wont hurt to have it as it might be used in the future.  
* [Pololu 37d motor 30:1 330rpm WITHOUT Encoder Item #2742](https://www.pololu.com/product/4742)
 _NOTE: The Dome Motors are available as 12v or 24v.  Which you should pick depends on your power system, and how much voltage you can supply the Motor in your droid._

No matter which of these motors you choose, also order the [goBILDA® Sonic Clamping Hub 1309-0016-1006](https://a.co/d/00x8EnGC) to attach the 3d printed gear to the motor's shaft.
 
## **Dome Motor Controller**:
To interface the motor with your chosen system, you need a dome motor speed controller. the Syren10 is the most popular. 

* [SyRen 10A regenerative Motor Driver](https://www.dimensionengineering.com/products/syren10)

  NOTE: Availability and Shipping times will vary. While not available from Amazon or AliExpress, you should be able to find it from several vendors. 

## **Drive Motors**:  
To make R2 drive, you'll need motors in the left and right feet. There are two ways to handle this.   A Brushless Hub Motor with Electronic Speed Controller or Brushed Motor with Sabertooth.  The main Early Bird R2 files have information and the files you need for using Brushless/FlipSky ESCs.   There is a community folder with information and files you need if you select Brushed/Sabertooth  Because I had a donor hoverboard I could take the brushless motors from it (in stead of having to buy any) and use the FlipSky ESCs. If you have a donor hoverboard, there are special foot shells available in the Michael Baddely FB Group File Section, they were created and [uploaded by Steve Wagg.](https://www.facebook.com/groups/MrBaddeley/permalink/4210473849281171)  

* [FLIPSKY Mini V6 MK5 with Power Button Base on VESC6.6](https://a.co/d/060emWTk)  This is the speed controller. You need 2.
* [4" Hub Motor](https://a.co/d/00zv9lx9)  This is the brushless motor. You need 2.  L-Faster is the preferred brand. This fits the standard MK4 feet files. If you receive one with shorter shafts, please see ->  leftfoot/leftsuspensiondriveoption/optionshortbolt simillaryly RightFoot...    on Mr Baddeley's OneDrive/GoogleDrive.   

## **Servos**:  
If you want the blue panels in your dome to open/close, or you printed the Complex body and want the doors to open/close, or the holo projectors and utility arms to move, you’ll need servos.    The PDFs in the EarlyBird \-\> MK4 AstroMech folders will call out what servo models to use in the different positions.

Some examples, you can order any brand you want, you may find others are more reliable, or last longer.  But these work, and are what I ordered. 

* Dome Panel Servos -  [MG90S 9G Micro Servo Motor Metal Gear](https://a.co/d/0hK7VvNN)
* Dome Panel Servo (HIGH Quality -> [Vorpal Brand MG90 Micro Servo](https://vorpal-robotics-store.myshopify.com/products/vorpal-brand-mg90-micro-servos)
* Utility Arm Servos -  [Deegoo-FPV MG996R Full Copper Gear Digital Servos](https://a.co/d/07wSAzTW)

## **Servo Controller**:  
If you plan to have opening panels, or other accessories that are driven by servos, the Pololu Mini Maestro is more powerful and may be better suited for future enhancements to DroidLink. That being said, with recent DroidLink updates PCA9685 Servo Drivers are also now compatible and a less expensive option. 

* [Mini Maestro 24](https://www.pololu.com/product/1356)  Can control up to 24 servos.   
* [Mini Maestro 18](https://www.pololu.com/product/1354)  Can control up to 18 servos  
* [Mini Maestro 12](https://www.pololu.com/product/1352)  Can control up to 12 servos

* PCA9685 OPTION ->   [PCA9685 16 Channel 12-Bit PWM Servo Motor Driver ](https://a.co/d/002JodWX)  These are now supported by DroidLink with a UI that allows for calibration and setup.  

NOTE: in the Dome it is recommended to use either two Mini Maestro 18 or two PCA9685s as your servo controllers. One for panels and one for holo projector movements.  

If using Maestro in dome, you could also use Maestro Mini 24 for panels, and Mini 12 for Holo Projectors.

NOTE: it is NOT recommended to get a Micro Maestro (6) due to its limited internal memory/script size, and ability to control only 6 servos.   The low script size will prevent you from doing more servo sequences, as well as complex sequences. 

## **Servo Savers**:   

When it comes to opening and closing the panels, there is a solid bar or linkage between the end of the arm of the servo (also known as the horn) and the hinge for the panel.  If the panel gets stuck while the servo is trying to turn, the servo keeps trying to turn and could get burned out, or break teeth inside.  Instead of that fixed length bar, servo savers use springs and tension to allow some extra play and movement. The servo can continue to turn a little bit, while the panel is stuck, thus preventing the servo from burning out.

Typically, you make them by ordering the individual parts and assembling them.  For example, I purchased ball joints, push rods, springs and linkage stoppers off Amazon, and put mine together.  And I got a cutter to cut the push rods shorter. There are many posts on the Mr Baddeley Facebook page on what to order and how to make them.

Parts list for what I used to make mine: 

* [Ball Rod End](https://a.co/d/0ic40TC6)
* [uxcell M2x250mm Pushrod](https://a.co/d/068ZLsOn)
* [Linkage Stoppers Connecting Servo Arm](https://a.co/d/0ejom2aS)
* [12pcs Set-Screw Collars 2.1mm Bore](https://a.co/d/08673fvj)
* [10Pcs Compression Spring, 3mm OD, 0.3mm Wire Size, 10mm Free Length](https://a.co/d/07ot5Ybm)

Assembled view of the Servo Saver (click image for larger view):

<img width="344" height="272" alt="image" src="https://github.com/user-attachments/assets/4aed617d-a9b2-4b38-a59c-4a513034f974" />


Note:  To turn the nut of the ball end into the hinge, you need a small, thin wrench.  I didn't have one, so I made a 3d Printed one [Ball Rod End wrench](https://makerworld.com/en/models/3171857-small-wrench-for-uxcell-m2-ball-rods-end#profileId-3586211)

NOTE: To trim off the excess length of the Pushrod, you'll need a Cable Cutter like one of these:
* [Workpro Cable Cutter](https://a.co/d/03sPPida)
* [8 Inch Cable Cutters](https://a.co/d/03tiTCQi)
* [PITTSBURGH 10 in. Cable Cutters](https://www.harborfreight.com/10-inch-cable-cutter-40507.html)
* [Klein Tools High-Leverage Compact Cable Cutter](https://www.homedepot.com/p/Klein-Tools-High-Leverage-Compact-Cable-Cutter-63215/312213228)
* [WORKPRO Mini Bolt Cutter 8-inch](https://a.co/d/04WLX16o)

## **Servo Wire Extensions**:  
(aka 3 wire extenders)
If your servo wires, or PWM wires are not long enough,  these are a great way to extend them.
* [30 Pcs 3-Pin Extension Cable Cord Male to Female Lead Wire](https://a.co/d/0f83B7xD)  Multiple lengths of wires that can extend the 3pin wires to the ESP32 breakout boards. 

# **Power**: 

When it comes to powering your system there are many options and configurations which are all outside of DroidLink. This section doesn’t provide links to parts, only highlights some options. 

## **Power Source**: 
Many use tool batteries of various voltages and Ah ratings.  Please ensure it has onboard Battery Management System for optimum performance. 

* [Ryobi 18V Lithium HighPerformance](https://www.homedepot.com/p/RYOBI-ONE-18V-Lithium-Ion-4-0-Ah-Battery-2-Pack-PBP2005/316767033)  are a popular option. They are available as 4AH (minimum for an R2 unit),  6Ah, 8Ah or 12Ah. Higher Ah rating provides longer run time.  Often two-packs go on sale.  
* Clones [are available on Amazon](https://a.co/d/02RyX91n)     
    
  NOTE: There are various battery boxes and mountings available on Makerworld and the MrBaddeley Facekbook page. 

## **Voltage Converters (aka Buck Converters)**: 
Here too there are many options. These are needed to step down voltage from 18, 20 or 24volt batteries to 12v and 5V the electronics use.  Some choose to go with adjustable or variable output BUCKs, others with fixed output BUCKs. Do Not connect anything to the Output of an adjustable converter until AFTER you have configured it for the proper output voltage.  Failure to do so could harm your components\!

When shopping for a converter Pay attention to the Voltage(V) and Current (Amp or A) output to ensure you have a BUCK that can handle the components it will be supplying power to.   For example, there are some smaller adjustable Buck’s that only can output 2Amps.  While this might be enough if you are running just Astropixels or such, it will not be enough if you want to run a large number of servos, your dome motor, or such. 

Some Examples:
* [TOBSUN Step Down Regulator 12V/24V to 5V 15A 75W](https://a.co/d/0awfgCMC) small but capable regulator which takes up to 24v in, and steps it down to 5v 15A.  This is a great option for your dome, as well as servos in the body.
* [DROK DC Buck Converter, 5.3V-32V to 1.2V-32V 12A Adjustable Power Supply](https://a.co/d/02iev547)  this takes up to 32V in, and steps it down as low as 1V.  Without added cooling it’s rated to support up to 8Amps (12v if you add a fan to cool it), so it’s good all-around one. It has a display to show output current(A) and voltage(V). It can be used in both the Body and Dome.  NOTE: A fully loaded Dome might need two of these to power everything.
* [DROK DC Buck Converter Adjustable Voltage Regulator 12V 6V-32V to 1.5-32V 5A](https://a.co/d/0dVWCDhi)  this is very similar to the other, except it only does a maximum of 5Amps so it can’t power as much simultaneously. Not recommended if you're trying to power a large number of servos from it.  
* [DC HOUSE 20A 240W 12V Golf Cart 48V 36V to 12V](https://a.co/d/0gNxa7J9)  It takes voltage in, and outputs a non-adjustable 12V up to 20A output. Ideal if you have many options installed in your Droid that need 12V, if your batteries are greater than 12v.     
  [DC-DC 36V 48V to 12V 20A 240W Golf cart, Buck Converter](https://a.co/d/0jbcqF9p)  another that outputs a non-adjustable 12V up to 20A output.    
* [HOMELYLIFE Voltage Converter DC 12V 24V Step Down to 5V 20A 100W](https://a.co/d/0gjXog5l)  It take the 24V or less input voltage and steps it down to a constant 5V up to 20A.



## **Barrel Conenctor**:

The breakout boards can take 6v-12v input via barrel connector.  These are the connectors size needed. Most use the 90 degrees, however some decided to use straight, it just depends on your MCU layouts and physical constraints. 

* [DC Power Pigtail Cable, 2-Pack 5.5mm x 2.1mm 90 Degree Right Angle DC Barrel Male](https://a.co/d/07zXo86P)

Or

* [10 Pairs 12V 5A DC Power Pigtail Barrel Plug Connector Cable, 2.1mm x 5.5mm Male Female DC Pigtail](https://a.co/d/0hzsk7Tl)  



## **Slip Ring**:

The Slip Ring is essental as it takes the wires from the body up to the dome without them getting twisted as R2's head rotates. You need one that is a 22mm body.  Because DroidLink utilizes ESPNow wireless protocol, only power is needed for the dome. While you could use a two wire slip ring,  if the pogo pins disconnect, the dome loses power. Consider driving over a bumpy road, there might be enough vibration for the pogos to make intermittent connections.  Therefore having extra wires in the slip ring,  allows for having redundant power lines all the way up, so get at least a 6 wire slip ring which would allow for 3 pairs of positive and negative into the dome. 

Examples:
  
 * [Taidacent 6-30A Slip Ring Collector Ring Rotary Electrical Contact Connector (12 Wires 5A)](https://a.co/d/0hdQ0N0z)  has 12 wires total
 * [Taidacent 4 wire 15A Electrical Slip Ring](https://a.co/d/0i5NMRmg)  has 4 wires total.  You can use 1 ground and 3 for voltage to have multiple voltage paths.
  

## **Pogo Pins**:

Pogo pins are magnetic wire connectors.  They will allow you to remove/replace the dome without having to plug/unplug wires each time. 

An Example:

* [20Pairs 3Pin Spring Loaded Magnetic Pogo Pin Connector 3 Positions Magnets Pitch 2.3MM Through Holes Male Female Probe Accessories, Black, 500455715](https://a.co/d/00EvOre5)  These do work with the Mr. Baddeley files  See the 3PinMagTag DomeA.stl and the like in the EarlyBird\MK4 Astromech\Body\Basic Body\Dome Gear Motor Slipring  folder. 



## **Fuses**: 
Fuses add protection for your circuits and subsystems.  The intent is, if there is something wrong in your system, the fuse blows before your other components.  Some run with a single fuse off their main battery into a bus bar to distribute power, others run power from the battery into a Fuse Block which distributes power and provides fuse protection for each subsystem (drive motor, dome motor, DroidLink Master, Power to Dome, etc).  The advantage to a fuse block and individual fuses per subsystem is that if you experience an issue with one subsystem, it won’t take out your other subsystems. 

* [6 Way Fuse Block Box 12V/24V DC, ATC/ATO Fuse Panel with LED Display](https://a.co/d/0h1Q94VS) suitable for 6 circuits, of 12v up to 32v with real time voltage display.  It should also work with 5V.   
* [Nilight \- 50029R 120 Pcs Standard Blade Fuse Assorted Set with 10 Pack 14 AWG Inline Fuse holders](https://a.co/d/0b8S5fsr).   Comes with an assortment of 5A/7.5A/10A/15A/20A/25A/30A AMP blade fuses wth 10 Inline Fuse Holders.  Splice the inline fuse holder into the positive side of your circuit’s power lead, insert a fuse, and that circuit is protected. 

## **Lever Wire Connectors or Wago Connectors**: 
for those who can’t or don’t like to solder, these connectors allow relatively secure connections to various wire sizes.  I make use of these extensively in my R2. 

* [65 Pcs Lever Wire Connector assortment with storage box](https://a.co/d/0fl65G21)   nice assortment to connect and split wires  
* [60 pcs XHF Colourful Conductor Compact Connectors](https://a.co/d/08A3VhUc)  great to color code your wires as you connect/extend them.   
* [DIN Rail Terminal Blocks](https://a.co/d/01A853dZ)  these are a great alternative to bus bars for power distribution.  Multiple options like 2 in 10 out (make 1 \+/- combo into 5), 2 in 8 out, etc.
* [Plugable Lever Wire Connectors](https://a.co/d/08TIA8Ty)  Lever connectors for the wires, but a plug in the middle.  Allows you to plug/unplug your connections while using solderless Lever Wire Connectors for the wires. 2, 3 and 4 wire versions are available.
* [Wago Lever Nuts 90pc assortment with case](https://a.co/d/09LqwN3n)  
  
  NOTE: some 12gauge wires may not properly fit into these connectors. 

## **Wires**:   
Typically, your wire gauge (or AWG) should be sized for the current (amp) or power (watts) you expect to run across it and add a 25% as a margin for error.  That being said, many use the following as a general guide: 

* 12 AWG to carry up to 36 volts.    
* 14 AWG to carry up to 24 volts.   
* 16 AWG to carry up to 18 volts.   
* 18 or 20 AWG to carry 12 volts.  
* 20 or 22 AWG to carry up to 5 volts  
* 18, 20 or 22 AWG for PWM signals, USB signals, etc. 

**Various PWM wires and splitters**  _(in no particular order)_

* [Servo Extension Cable Lead Wire 100mm 3.93 inch 3 Pin Cord Male to Male](https://a.co/d/08lj3EBl)
* [20pcs 26awg 7.87in 20cm 200mm Quadcopter Servo Extension Lead Futaba JR Male to Male](https://a.co/d/0jiRYk0r)
* [30 Pcs 3-Pin Extension Cable Cord Male to Female Lead Wire Connectors for Servo Extension](https://a.co/d/08w3JjyZ)
* [6 Pcs JR Futaba Style Servo 1 to 2 Y Harness Leads Wire Splitter Cable](https://a.co/d/0cHdMSqC)
* [20Pcs Servo Extension Cable and Y Harness Splitter](https://a.co/d/0ejWHS4A)


## **[West Works 3D Prjects:](https://github.com/bjwest9738)** ##

Radar Eye Display

* [2.8-inch 480 x 480 Round RGB-666 TFT Display 5852](https://www.adafruit.com/product/5852)
* [Qualia ESP32-S3 for TTL RGB-666 Displays 5800](https://www.adafruit.com/product/5800)
* [Micro SD SPI or SDIO Card Breakout - 3V Only 4682](https://www.adafruit.com/product/4682) 
  * ALTERNATE [MicroSD card breakout board+ 254](https://www.adafruit.com/product/254)   Only if you can not get the 4682 board.
* [40-pin FPC Extension Board with 200mm Ribbon Cable 2098](https://www.adafruit.com/product/2098)
* [Compact 40-pin 0.5mm FFC/FPC Extender 4523](https://www.adafruit.com/product/4523)
* [3.93 inch 3 Pin Cord Male to Male JR Plug](https://a.co/d/0eDVaXV7)  these are only needed if you're using either of the MicroSD board. You'll want to use as short of wires as you can. 4 Inches and under are recomended. 




