<p align="center"><img src="../V1.1.1/assets/guide/image49.jpg" alt="Uzebox V5.0" width="600" ></p>

# Uzebox Omega assembly guide
For Uzebox Omega revision v1.5

> [!NOTE]  
> This assembly guide was written with consideration of the electronics beginner who only has a minimal set of tools. Some of the methods described in this guide are makeshift solutions for those without more professional tooling. Use the method which works best for you.

> [!IMPORTANT]  
> The Omega v1.5 is untested. No v1.5 boards had been built when this guide was written. Most of the photos in this guide show an Omega v1.1.1 board, which is laid out the same as v1.5 except for the parts described in [What's new in v1.5](#whats-new-in-v15). Where v1.5 differs, a diagram of the v1.5 board is shown instead. To build an Omega v1.1 to v1.4 or v1.1.1, use the [Omega v1.1.1 assembly guide](../V1.1.1/Uzebox-Omega-V1.1.1-assembly-guide.md).


## Revision History
| Version | Date | Author | Description |
| :---- | :---- | :---- | :---- |
| 0 | 01-Nov-2012 | A.Bourque | Initial release |
| 1 | 6-Nov-2012 | A.Bourque | Minor corrections |
| 2 | 28-Jan-2014 | A.Bourque | Minor changes |
| 3 | 27-Jan-2015 | A.Bourque | Added replacement parts for EXT header and SD card socket |
| 4 | 21-Feb-2015 | A.Bourque | Added preliminary troubleshooting section |
| 5 | 26-Nov-2015 | A.Bourque | Minor improvements |
| 6 | 1-Feb-2016 | A.Bourque | Added note regarding power button |
| 7 | 15-Nov-2016 | A.Bourque | Added notes for PCB rev 1.3.1 and references to the Uzenet interface. |
| 8 | 13-Aug-2024 | A.Bourque | Ported the assembly guide to GitHub and added minor improvements. |
| 9 | 28-Aug-2024 | D.MacDonald | Several additions and improvements. |
| 10 | 17-Sep-2024 | D.MacDonald | Add solder flux, a video cable and a SNES controller to the "Other parts required" table. |
| 11 | 11-Jul-2025 | D.MacDonald | Started work on modifying the Uzebox assembly guide for the Uzebox Omega. |
| 12 | 16-Dec-2026 | D.MacDonald | Updated for the Uzebox Omega v1.5. |

## What's new in v1.5

The Omega v1.5 adds the SD card and SPI bus fixes from the [Uzebox v5.1](https://github.com/Uzebox/uzebox/tree/UzeboxV5.1), uses pin PA6 to switch the optional ESP-12 WiFi module on and off as the Uzebox v5.1 does, and builds the CVBS video sync fix into the PCB. Compared with the v1.1.1, these parts are new or different:

| Part | Value | DigiKey part number | Notes |
| :---- | :---- | :---- | :---- |
| **D2** | BAT85 Schottky diode | BAT85S-TAPCT-ND | Replaces the 301Ω resistor R26. It only works one way round: the band goes towards the ATmega. |
| **R29** | 3.16KΩ | 3.16KXBK-ND | Was 562Ω. |
| **R14** | 301Ω | 301XBK-ND | New. Mounted standing upright, next to the SD card resistors. |
| **R13** | 562Ω | 562XBK-ND | New. The CVBS video sync fix, mounted standing upright next to the CVBS jack footprint. It replaces the JP1 header and the hand-soldered "video fix" resistor of older Omegas. |
| **R15** | 3.16KΩ | 3.16KXBK-ND | New. Next to the SPI SRAM socket (U6). |
| **R16** | 3.16KΩ | 3.16KXBK-ND | New. Next to the EXT header. |
| **R12** | 10KΩ | 10.0KXBK-ND | Optional, as on older Omegas. Not in the DigiKey BOM. |
| **C19** | 100nF | 478-3192-ND | Optional, as on older Omegas. Not in the DigiKey BOM (it is the same part as C3, C4, C5 and C12). |

<p align="center"><img src="assets/guide/omega-v1.5-new-parts.png" alt="Omega v1.5 board with the new and changed parts highlighted" width="800"></p>

## Parts list verification
> [!IMPORTANT]  
> Ensure you have all the required parts before starting. The [Omega v1.5 DigiKey BOM](Uzebox-Omega-1.5-BOM-DigiKey.xlsx) can be uploaded to DigiKey's [MyLists](https://www.digikey.co.uk/en/mylists/) to order all of the parts except the SNES connectors.

<!--
> [!TIP] 
> Click on the images for a bigger view.
-->
| Component Image | Schematic Reference | Description | DigiKey part number |
| ----- | ----- | ----- | ----- |
| <img src="../V1.1.1/assets/guide/image66.png" alt="Uzebox Omega PCB" width="250" > | N/A | Uzebox Omega v1.5 printed circuit board (PCB) | N/A |
| <img src="../V1.1.1/assets/guide/image42.png" alt="Power Jack" width="250" > | U5 | DC power jack | CP-002A-ND |
| <img src="../V1.1.1/assets/guide/image36.png" alt="Audio RCA Jack" width="250" > | AUDIO | Audio output RCA jack (Red or white) - optional | CP-1420-ND |
| <img src="../V1.1.1/assets/guide/image67.png" alt="Mini DIN RGB SCART AV output" width="250" > | X1 | A female, 9 pin mini DIN socket | 2092-KMDGX-9S-BS-1-ND |
| <img src="../V1.1.1/assets/guide/image68.png" alt="Right-angled ISP programming port" width="250" > | ISP | Right-angled Atmega644 programming ports are preferred over vertical ones. | 2057-BHR-06-HUA-ND or 75867-231LF-ND |
| <img src="../V1.1.1/assets/guide/image29.png" alt="Extension Header" width="250" > | EXT | Extension port header - optional | 10129381-916001BLF-ND |
| <img src="../V1.1.1/assets/guide/image52.png" alt="DIP-40 Socket" width="250" > | MCU | DIP-40 socket for the Atmega644 | 3M5471-ND |
| <img src="../V1.1.1/assets/guide/image12.png" alt="Tactile Switches" width="250" > | POWER / RESET | Tactile 	switches (x2) | TS02-66-43-BK-100-LCR-D |
| <img src="../V1.1.1/assets/guide/image50.png" alt="SD Card Socket" width="250" > | SD/MMC | Secure Digital memory card socket. One of the two possible models has a soldering wing on the right side only. | 732-3816-1-ND |
| <img src="../V1.1.1/assets/guide/image3.png" alt="SNES Connector" width="250" > | SNESP1 SNESP2 | SNES gamepad connectors (x2) | Not sold by DigiKey. <a href="https://vi.aliexpress.com/item/32828261927.html">AliExpress</a> |
| <img src="../V1.1.1/assets/guide/image39.png" alt="18pF Capacitors" width="250" > | C1,C2 | 18pF ceramic capacitors | 399-9718-ND |
| <img src="../V1.1.1/assets/guide/image21.jpg" alt="100nF Capacitors" width="250" > | C3,C4,C5, C12 | .10uF (100nF) ceramic capacitors | 478-3192-ND |
| <img src="../V1.1.1/assets/guide/image22.png" alt=".33uF Capactitor" width="250" > | C11 | .33uF (330nF) ceramic capacitor | 478-5733-ND |
| <img src="../V1.1.1/assets/guide/image1.png" alt="1uF Capacitors" width="250" > | C16,C20 | 1uF electrolytic capacitors | 399-ESK105M350AE3AA-ND |
| <img src="../V1.1.1/assets/guide/image41.png" alt="301 Ohm Resistor" width="250" > | R2,R14, R27,R28 | Resistor 301Ω 1% (Orange, black, brown, black, brown) | 301XBK-ND |
| <img src="../V1.1.1/assets/guide/image53.png" alt="560 Ohm Resistor" width="250" > | R13,R30, R31 | Resistor 562Ω 1% (Green, blue, red, black, brown) | 562XBK-ND |
| <img src="../V1.1.1/assets/guide/image48.png" alt="806 Ohm Resistor" width="250" > | R3,R6,R10,R18 | Resistor 806Ω 1% (Gray, black, blue, black, brown) | 806XBK-ND |
| <img src="../V1.1.1/assets/guide/image4.png" alt="1.58K Ohm Resistor " width="250" > | R5,R9,R17 | Resistor 1.58KΩ 1% (Brown, green, gray, brown, brown) | 1.58KXBK-ND |
| <img src="../V1.1.1/assets/guide/image59.png" alt="3.16K Ohm Resitor" width="250" > | R1,R8,R15, R16,R22,R29 | Resistor 3.16KΩ 1% (Orange, brown, blue, brown, brown) | 3.16KXBK-ND |
| (no picture) | R4 | Resistor 162Ω 1% (Brown, blue, red, black, brown). Any value from 150Ω to 220Ω will do. | 13-MFR-25FBF52-162R-ND |
| <img src="../V1.1.1/assets/guide/image51.png" alt="Atmega644 Microcontroller" width="250" > | MCU | ATmega644 microcontroller | ATMEGA644A-PU |
| <img src="../V1.1.1/assets/guide/image54.png" alt="Crystal" width="250" > | XTAL | 28.63636Mhz crystal | XC1728-ND |
| <img src="../V1.1.1/assets/guide/image23.png" alt="3.3V Voltage Regulator" width="250" > | IC1 | 3.3V voltage regulator | MCP1700-3302E/TO-ND |
| <img src="../V1.1.1/assets/guide/image33.png" alt="5V Voltage Regulator" width="250" > | IC2 | 5.0V voltage regulator | MC7805ACTGOS-ND |
| <img src="../V1.1.1/assets/guide/image35.png" alt="Rectifier Diode" width="250" > | D1 | Rectifier diode | 641-1310-1-ND |
| <img src="assets/guide/BAT85S-TAPCT-ND.jpg" alt="Rectifier Diode" width="250" > | D2 | BAT85 Schottky diode. A small glass diode with a black band at one end. | BAT85S-TAPCT-ND |
| <img src="../V1.1.1/assets/guide/image58.png" alt="LED" width="250" > | LED1 | Power	LED | 67-1056-ND |
| <img src="../V1.1.1/assets/guide/image80.jpg" alt="DIP-8 Socket" width="250" > | U6 | SPI SRAM socket - optional | AE9986-ND |
| <img src="../V1.1.1/assets/guide/image81.jpg" alt="1Mb SPI SRAM" width="250" > | U6 | 1Mb (128KB) SPI SRAM IC - optional | 23LC1024-I/P-ND |

## Tools required

To assemble this kit you will need the following tools:

| Tool | Description |
| :---: | ----- |
| <img src="../V1.1.1/assets/guide/image2.png" alt="Soldring Iron" width="150" > | A basic soldering iron, 25W-40W. |
| <img src="../V1.1.1/assets/guide/image9.png" alt="Solder" width="150" >  | Solder, rosin core, 60/40 type. |
| <img src="../V1.1.1/assets/guide/image16.png" alt="Long Nose Plyers" width="150" >  | Long nose pliers. |
| <img src="../V1.1.1/assets/guide/image37.png" alt="Shear Cutters" width="150" >  | Regular cutters will do fine, but shear cutters will do a better job. |
| <img src="../V1.1.1/assets/guide/image28.png" alt="LED" width="150" >  | A basic multimeter is not essential but highly recommended for verifications and troubleshooting. |
| <img src="../V1.1.1/assets/guide/avrispmk2.jpg" alt="AVRISpmk2" width="150" >  | An AVR ISP programmer. Required to flash the Atmega644 microcontroller. Alternately, you can flash the Atmega using [avrdude](https://uzebox.org/wiki/Avrdude) and the GPIO header of a Raspberry Pi or similar.|

## Other parts required

| Part | Description |
| :---: | ----- |
| <img src="../V1.1.1/assets/guide/image55.jpg" alt="Power supply" width="150" >  | A standard 7-12VDC barrel connector power supply with a center-positive, 5.5x2.1mm tip. See the Omega's text BOM for a few suitable DigiKey PSUs. |
| <img src="../V1.1.1/assets/guide/image69.png" alt="Sega Mega Drive / Genesis 2 RGB SCART cable" width="150" >  | A Sega Mega Drive 2 / Sega Genesis 2 compatible 9 pin mini DIN to RGB SCART cable. [Shielded, CSYNC cables](https://uzebox.org/wiki/Uzebox_SCART_Interface#SCART_cables) are recommended for the best sound and video quality. The v1.5 has the CVBS sync fix built in, so cheaper CVBS cables should also work. |
| <img src="../V1.1.1/assets/guide/image65.png" alt="SNES controller" width="150" >  | A [SNES controller.](https://uzebox.org/wiki/FAQ#Where_can_I_buy_Uzebox_compatible_controllers?) |
| <img src="../V1.1.1/assets/guide/image63.jpg" alt="Solder flux" width="150" >  | Solder flux. Not strictly required but flux makes it much easier to solder the SNES connectors and SD card socket.|


## Building the kit
### Assembling the power supply section

<table>
    <tr>
        <td width="50%"><img src="../V1.1.1/assets/guide/image70.png" alt="" width="600"></td>
        <td>If your power jack is too far out of alignment it can prevent you correctly inserting the mini DIN AV socket. I use Blu Tack or some other putty-like adhesive to keep the power jack correctly aligned whilst soldering it.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image24.jpg" alt="" width="600"></td>
        <td>Insert the DC barrel jack. It is recommended that you start by soldering the power jack first. The main reason being it is quite easy to solder the power jack at an angle with the PCBs that use the circular power jack footprints instead of using slots, as used on later revisions of the Omega. The power jack can be tricky to desolder if you don't own a desoldering station/gun so if you mess up by not soldering the power jack on straight enough then you may as well start over with a new PCB if you don't own any desoldering tools.<br/><br/>Bend the pins on the soldering side to keep it held firmly in place. To ensure it's soldered flat, you can also put the 40 pin DIP socket underneath the PCB to level it up. Be sure to put plenty of solder on the three pins so that the jack is securely mounted.</td>
    </tr>
    <tr>
        <td width="50%"><img src="../V1.1.1/assets/guide/image17.jpg" alt="" width="600"></td>
        <td>Using pliers, bend the pins of <b>IC2</b>, the 5V voltage regulator, at a 90 degrees angle as pictured. Alternately, insert the legs into the PCB up to the notches then bend the top part until it is lying flat on the PCB. Whilst holding the regulator flat, use the edge of a ruler or maybe a file to bend the regulators legs flat against the PCB on the underside of the board.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image5.jpg" alt="" width="600"></td>
        <td>Mount <b>IC2</b> on the PCB along diode <b>D1</b>. Notice the diode has a white stripe on one end to indicate the direction of current. Ensure the band matches with the component’s drawing on the PCB. As with all future components you will solder, when inserting a component, bend its pins on the other side of the PCB so it holds in place.  Flip the PCB and solder all pins.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image40.jpg" alt="" width="600"></td>
        <td>Using the cutters, cut the pins excess wire. It is recommended that you wear eye protection when using wire cutters. You should hold wires whilst cutting them to stop the wire bits flying into someones eye.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image45.jpg" alt="" width="600"></td>
        <td>Add <b>C11</b> (.33uF), <b>C12</b> (100nF), <b>C16</b> (1uF), <b>C20</b> (1uF) and <b>IC1</b> (3.3v regulator). The electrolytic capacitors (the black or dark blue cans) have a polarity. The negative pin is marked with a white stripe and little minus signs on the side. Ensure the opposite pin (the longest one) inserts in the hole which has a little "+" next to it. Solder all pins and remove excess wire. That completes the power supply section.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image13.jpg" alt="" width="600"></td>
        <td>If you have a multimeter, let’s test what we have so far. Switch your multimeter to DC voltage measurement mode. Plug in the power supply and probe pin 1 and 7 on the P1 SNES connector footprint. If all goes well, you should measure around 5V. Unplug the power.<br/><br/>If you aren't getting around 5V, check your soldering. It's more likely to be a soldering issue than faulty components if you are new to soldering and the components are new. Heat up your soldering iron and touch up all of the solder joints made so far on the underside of the PCB then try another voltage measurement.<br/><br/>If you have a hot air gun you can try reflowing the joints. Heating the solder until you can see it start to melt without then using a solder sucker or wick to remove any of it can often fix substandard or faulty solder joints.</td>
    </tr>
</table>

### Assembling the microcontroller and sound section

<table>
    <tr>
        <td width="50%"><img src="../V1.1.1/assets/guide/image71.png" alt="" width="600"></td>
        <td>Add the DIP-40 socket and ensure the DIP socket notch is aligned with the MCU's notch as drawn on the PCB. Whilst holding the DIP socket in place on the PCB, you can use a ruler or a file to bend the sockets legs inwards to hold it steady whilst soldering. Add <b>XTAL</b> (crystal), <b>C1</b> and <b>C2</b> (18pF), <b>R3</b> (806Ω), <b>R22</b> (3.16KΩ), <b>AUDIO</b> jack (white or red) and the <b>ISP header.</b></td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image72.png" alt="" width="600"></td>
        <td>Insert the <b>MCU</b> (ATmega644) into the DIP-40 socket. Notice one end of the chip has a notch. You must insert the MCU so that this notch is aligned with the notch in the MCU silkscreen outline drawn on the top of the PCB.<br/><br/>To test that the audio jack and microcontroller are working, we need to use <b>avrdude</b> to flash the fuse settings of the microcontroller and also write a <b>.hex</b> of a Uzebox game to it. This requires that you connect your Uzebox's ISP header to a USB port on your computer using any avrdude compatible programmer.<br/><br/>The commands to flash the fuse settings and Uzebox ROM are covered on the Uzebox wiki's <a href="https://uzebox.org/wiki/Avrdude">Avrdude page.</a> Note that your Uzebox does not need to be powered when using avrdude, it is recommended that it is disconnected from the mains during the flashing process.<br/><br/>You can use any Uzebox rom that you can find a .hex file for to do this audio test, the only requirement is that the rom must automatically start playing music or sound because you'll be testing without a controller at first. The Arkanoid demo in the Uzebox github repository starts playing music as soon as it runs. I prefer to use <a href="https://uzebox.org/forums/viewtopic.php?p=33065#p33065">IKD.hex</a> because it's a good example of the Uzebox sound engine.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image73.png" alt="" width="600"></td>
        <td>Connect the RCA audio jack of the Uzebox to an RCA input on an amplifier or a TV with a RCA audio input jack. Make sure the volume of the TV or amp is about half way up and then attach power to the Omega. The Uzebox powers on automatically and boots straight into whichever ROM you chose to flash so you should be able to hear your chosen rom running if all is well.<br/><br/>Congratulations if you can hear it, give yourself a pat on the back!</td>
    </tr>
</table>

### Assembling the video section

<table>
    <tr>
      <td width="50%"><img src="../V1.1.1/assets/guide/image74.png" alt="" width="600"></td>
      <td>Assemble the video DAC by soldering <b>R1</b> (3.16KΩ), <b>R4</b> (162Ω), <b>R5</b> (1.58KΩ), <b>R6</b> (806Ω), <b>R8</b> (3.16KΩ), <b>R9</b> (1.58KΩ), <b>R10</b> (806Ω), <b>R17</b> (1.58KΩ), <b>R18</b> (806Ω) and <b>C3</b> (100nF), <b>C4</b> (100nF), <b>C5</b> (100nF). Cut all remaining pins and solder the 9 pin mini DIN socket.<br/><br/>NOTE: <b>R4</b> wasn't required by Uzebox v1.3.3. If you don't have a 162Ω resistor you can use one in the range 150Ω to 220Ω.</td>
    </tr>
    <tr>
        <td><img src="assets/guide/omega-v1.5-r13-sync.png" alt="Position of R13 on the Omega v1.5" width="600"></td>
        <td>Solder <b>R13</b> (562Ω) next to the <b>CVBS</b> jack footprint. R13 stands upright: bend one leg back down alongside the resistor body, then insert the resistor so that its body sits over the pad with the circle drawn around it.<br/><br/>R13 is the <a href="https://uzebox.org/wiki/Omega#Known_issues_and_fixes">CVBS video sync fix</a>, which had to be soldered on by hand on older Omegas. It lets the Omega work with cheap CVBS SCART cables as well as CSYNC cables, so there is no longer a JP1 header to set.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image76.png" alt="" width="600"></td>
        <td>Connect the SCART cable to your TV (or a <a href="https://uzebox.org/wiki/Uzebox_SCART_Interface#SCART_to_HDMI_converters">RGB SCART to HDMI converter</a>), then plug in the power. If your TV is configured to the right input, you should be able to see the video and hear the audio output from your Uzebox on your display. Give yourself a double pat on the back!</td>
    </tr>
</table>

### Assembling the SD card section

<table>
    <tr>
        <td width="50%"><img src="../V1.1.1/assets/guide/image77.png" alt="" width="600"></td>
        <td>The SD card socket is the trickiest component to solder, as the only SMD component of the Omega. Make sure the PCB is well lit and do not try to to solder the SD card socket if its late, you're angry or intoxicated.<br/><br/>If your SD socket includes one, keep the plastic retainer in place when soldering. It is recommended that you apply a thin layer of solder flux to the SD socket pads before soldering and that you use both a narrow gauge of solder wire, such as 0.3 to 0.5 mm and use a narrow, finely pointed soldering iron tip.<br/><br/>If you have a PCB assembly station or some helping hands availble to keep the board steady then you'll want to use them when soldering the SD socket, otherwise you may wish to clamp the PCB to your desk to keep it steady.<br/><br/>You may find it helpful to solder the two SD socket pads that are nearest to the edge of the PCB first to keep it anchored before you solder the rest of the SD socket legs. On v1.5 the pads for the socket's two metal side tabs are larger, which makes them easier to solder.<br/><br/>Feel free to remove the MCU from its DIP socket to give you a bit more room whilst soldering and try to avoid soldering the SD socket legs to the case of the SD card socket.</td>
    </tr>
    <tr>
        <td><img src="assets/guide/omega-v1.5-sd-card-section.png" alt="SD card section of the Omega v1.5" width="600"></td>
        <td>Complete the SD interface. The SD card parts on v1.5 differ from older Omegas and from the reference Uzebox, so check each one against the diagram:<br/><br/><b>R27</b> (301Ω), <b>R28</b> (301Ω), <b>R30</b> (562Ω) and <b>R31</b> (562Ω) are the voltage dividers.<br/><br/><b>D2</b> (BAT85 diode) goes where R26 used to be. It only works one way round: the band on the diode must line up with the band drawn on the PCB, on the left, towards the ATmega.<br/><br/><b>R29</b> is now <b>3.16KΩ</b>, not 562Ω.<br/><br/><b>R14</b> (301Ω) stands upright to the right of R29 to R31: bend one leg back down alongside the resistor body, then insert it so that its body sits over the pad with the circle drawn around it.<br/><br/>Then use <b>avrdude</b> to flash the <a href="https://uzebox.org/forums/viewtopic.php?t=9405">bootloader (Bootloader5.hex)</a> to the Uzebox so that you can test the SD card socket works by powering on your Uzebox and then inserting a <a href="https://uzebox.org/wiki/FAQ#What_is_the_recommended_way_to_format_a_SD_card_for_use_with_the_Uzebox?">FAT16 formatted SD card</a> with some <b>.uze</b> files on it to see if the bootloader lists the programs on the card. If it does, you're well on your way to having a fully working Uzebox.</td>
    </tr>
</table>

### Assembling the remaining parts

<table>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image85.jpg" alt="" width="600"></td>
        <td>Solder the SNES connectors. It is highly recommended that you apply some solder flux to the SNES connector pads before positioning the connectors, this will help the solder stick to the pads.<br/><br/>If you have the <a href="https://uzebox.org/wiki/3D_printed_case">3D printed Uzebox case</a> then the best way to solder the SNES connectors is to screw the Uzebox into the lower part of the case, align the connectors and then solder them whilst the PCB is in the case. Otherwise, you can use the following method.<br/><br/>If you don't have the Uzebox case, the Uzebox PCB needs to be raised by a few millimeters so that the pins of the SNES connectors lie flat on the pads with no gap. You can use a couple of credit/swipe cards stacked upon one another or several sheets of paper inserted below the PCB (but not under the connectors) to elevate the PCB to the right height so that the connector pins lie flat on the pads.<br/><br/>Hold the connectors firmly and center the pins in the middle of the pads, ensuring that there is no gap between the connector casing and the PCB. Once the connector is correctly positioned, use a small amount of Blu Tack or similar putty to keep the connectors in place whilst soldering. Having a SNES controller connected whilst soldering will prevent any of the pins getting misaligned by the heat of the soldering iron.<br/><br/>Begin soldering by heating just the pad for a second or two then both the pin and the pad then add solder, a lot of solder! Gently stroke the solder from the pin to the pad to bond the two. It’s easier to solder pins at both extremities of the connector first. The SNES connector plastic won't withstand a ton of heat before becoming loose, so solder them quickly. Use enough solder to ensure it will have good mechanical resistance.<br/><br/>After soldering the SNES connectors you can run the <a href="https://uzebox.org/wiki/Controller_Tester">Controller Tester</a> program, <b>ControllerTester.uze</b> from the demos folder of the Uzebox github repository to test that your joypads, joysticks and buttons all function correctly.</td>
    </tr>
    <tr>
        <td width="50%"><img src="../V1.1.1/assets/guide/image82.png" alt="" width="600"></td>
        <td>Add the <b>RESET</b> and <b>POWER</b> switches, <b>R2</b>(301Ω) and <b>LED1</b>. The longest pin on the LED is the anode and must be inserted in the hole with a little <b>+</b> next to it. Ensure the tactile switches are mounted horizontally as pictured.<br/><br/>Add <b>R15</b> (3.16KΩ), to the right of the SPI SRAM (U6) footprint, and <b>R16</b> (3.16KΩ), to the left of the EXT header. Their positions are shown in the diagram in <a href="#whats-new-in-v15">What's new in v1.5</a>. R15 keeps the SPI SRAM switched off while the ATmega is being reset or programmed, and R16 does the same for the ESP-12 WiFi module. Fit them even if you are not fitting the SPI SRAM or the ESP-12 yet.<br/><br/>You can also optionally solder the EXT header if you want to experiment with <a href="https://uzebox.org/wiki/UART">UART and UART MIDI</a> or you wish to use the Uzenet module via the EXT header.<br/><br/>If you're not using a <a href="https://uzebox.org/wiki/ESP8266">Uzenet module</a> you can add 128 KB of SPI SRAM by adding an 8 position DIP socket and an SPI SRAM chip. Remember to get the notch aligned when inserting the SPI DIP socket or the chip itself.<br/><br/>If you fit the ESP-12 WiFi module to the PCB, note that on v1.5 it is switched on by the ATmega's PA6 pin, as on the Uzebox v5.1. The module stays off until software sets PA6 high, so software written for older Omegas may need updating to use it.<br/><br/><b>R12</b> (10KΩ) and <b>C19</b> (100nF) are optional. A 10KΩ pull-up at R12 can prevent possible crashes caused by the ESP-12, and C19 is an additional capacitor on the ATmega's power supply pin.</td>
    </tr>
    <tr>
        <td><img src="../V1.1.1/assets/guide/image83.png" alt="" width="600"></td>
        <td>Plug a Uzebox compatible <a href="https://uzebox.org/wiki/Joystick">joystick</a> or <a href="https://uzebox.org/wiki/FAQ#Where_can_I_buy_Uzebox_compatible_controllers?">joypad</a> into the P1 controller port, connect the mini DIN socket to your RGB SCART TV. Insert a FAT16 formatted SD card containing some <b>.uze</b> files and then insert the power cable to test everything.<br/><br/><a href="https://uzebox.org/wiki/Tornado_2000">Tornado 2000</a> is useful to test the SD card socket because it won't run without a data file stored on the SD card. <a href="https://uzebox.org/forums/viewtopic.php?t=11717">Uzemod</a>, a MOD music file player, and <a href="https://uzebox.org/forums/viewtopic.php?t=11725">UzeboxPC</a>, an 8086 PC emulator that lets you run CP/M are useful for testing SPI SRAM because they won't run without it. You also need a <a href="https://uzebox.org/wiki/Uzebox_Keyboard_Interface">Uzebox PS/2 keyboard adapter</a> to run UzeboxPC.<br/><br/>Do not try to use the bare Uzebox on a metal or any other conductive surface without it being encased in at least the bottom half of a case to prevent shorts and damage to the hardware. It is recommended that you build the Uzebox 3D printed case or design your own to help protect it.<br/></br><b>IMPORTANT</b> The Uzebox bootloader (aka the <b>Gameloader</b>) allows you to load games stored on SD card. To enter the bootloader, hold any button on the P1 controller while pressing and releasing the reset button. Whilst in a game, you can push <b>Select+Start+Y+B</b> to reset the game and get back to the gameloader.<br/><br/>Have fun!</td>
    </tr>
</table>

## Troubleshooting
Head to the [Uzebox forum](https://uzebox.org/forums) for support assembling the Uzebox Omega. The [Uzebox wiki](https://uzebox.org/wiki) also contains a wealth of information.

## Assembly guides for older Uzebox versions
To assemble an Omega v1.1 to v1.4 or v1.1.1, use the [Omega v1.1.1 assembly guide](../V1.1.1/Uzebox-Omega-V1.1.1-assembly-guide.md). To assemble older version of the Uzebox (before version 5.0 / F5), you can refer to the [archived assembly guide](http://uzebox.org/files/UzeboxAssemblyGuideV1.7.pdf).

## Recommended AVR ISP Programmers 
An ISP programmer is required to flash the ATMega644 with the bootloader and games. Common models are:
* Atmel/Microchip AVRISP MK2 clones (Digikey, Amazon, AliExpress)
* Olimex AVR-ISP-MK2 (Mouser)
* Arduino (Everywhere. Search for "USBASP AVR programmer")

## Recommended shielded CSYNC RGB SCART cables

[Sega Mega Drive 2 & Genesis 2 RGB Scart Cable](https://coolnovelties.co.uk/shop/sega-mega-drive-ii-genesis-ii/85-sega-mega-drive-2-genesis-2-rgb-scart-cable-070569350505.html) Foil screened CSYNC cable with an additional copper braided layer. Good quality cable at a great price. Cool Novelties were the first company ever to advertise a product being compatible with the Uzebox Omega.

[Sega Mega Drive 2 / Genesis 2 RGB SCART PACKAPUNCH PRO CABLE](https://www.retrogamingcables.co.uk/sega-mega-drive-2-sega-genesis-2-rgb-av-scart-cable-tv-lead)

[Sega Mega Drive/Genesis 2 RGB SCART Cable](https://www.retroupgrades.co.uk/product/md2-scart/)

## Uzebox Omega compatible SCART to HDMI converters

[LiNKFOR SCART to HDMI Converter](https://www.amazon.co.uk/LiNKFOR-Converter-Adapter-Supports-Headphone-Scart-HDMI/dp/B078JJMR5J/) The LiNKFOR converter accurately reproduces the Omega's colours and gives a good quality picture. I have also successfully tested this adapter with my Amiga and Atari ST(e) computers and it features SPDIF optical audio output.

The advantages of the [LEVELHIKE HDMI converter cable](https://www.amazon.com/gp/product/B07Z5W7QS7/) are its small size and its integrated cable means you don't also need to buy a shielded cable to get good sound quality from the SCART cable. The down side is that it is only really compatible with the Mega Drive and the Uzebox Omega and the colours aren't accurate, at least not for the Omega.

[deleyCON SCART to HDMI Converter](https://www.amazon.es/dp/B06XR89RZN?ref=ppx_yo2ov_dt_b_fed_asin_title)

The Open Source Scan Converter has trouble maintaining video sync for some Uzebox programs that use sound and thus is not recommended.
<br/><br/>
<img src="../V1.1.1/assets/guide/cc-bysa.png" alt="Creative Commons BY-SA">

Pictures and content of this document are released under a [Creative Commons Attribution-Share Alike 3.0 Unported License](http://creativecommons.org/licenses/by-sa/3.0/).  
Uzebox is a reserved trademark.  
Copyright © Belogic
