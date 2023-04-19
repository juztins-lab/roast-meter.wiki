<img src="https://github.com/juztins-lab/roast-meter/blob/main/assets/logo.png" width=25% height=25%>

# CAUTION

The Roast Meter is an open source, owner-built electrical device.  No warranty for fitness or safety is implied or expressly stated for the Roast Meter.  This includes but is not limited to the software, case design, and all instructions for how to build and use the Roast Meter.  Each person who builds and uses the Roast Meter does so at their own risk.

# Getting Started

- Get your hardware
- Print your 3D case and apply glass sensor window
- Assemble the electronics and install the software
- Put everything into the case

# Prerequisites

## Hardware

- [Artemis Thing Plus](https://www.sparkfun.com/products/15574)
- [MAX 30101 Sensor](https://www.sparkfun.com/products/16474)
- [Micro OLED](https://www.sparkfun.com/products/14532)
- (1) [50mm QWIIC Cable](https://www.sparkfun.com/products/14426)
- (1) [100mm QWIIC Cable](https://www.sparkfun.com/products/14427)
- [USB-C to PC Cable](https://www.sparkfun.com/products/14743)

## Software

- [Arduino IDE](https://www.arduino.cc/en/software)
- [Micro OLED Library](https://github.com/sparkfun/SparkFun_Micro_OLED_Arduino_Library/archive/refs/heads/main.zip)
- [MAX30101 Library](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library/archive/refs/heads/master.zip)

## Misc

- [Lab slides, 1mm thick and 25.4 mm wide](https://www.amazon.com/AmScope-BS-72P-100S-22-Pre-Cleaned-Microscope-Coverslips/dp/B00L1S93PS)
- (4) M3 x 16mm screws
- (8) M3 x 4mm screws
- Super Glue
- If building the internal battery powered version also needed:
  - [LiPo Battery with JST Connector no bigger then 35 x 25 mm](https://www.amazon.com/Battery-Rechargeable-Lithium-Polymer-Connector/dp/B07BTWMM8H)
  - [5mm slide switch (SS12F15)](https://www.amazon.com/dp/B08H594X92)
  - (2) M2 x 2mm screws
  - Wire for power switch

## Tools

- Stanley/X-Acto knife with new blade to score glass for cutting
- Ruler and pen
- Pliers, screwdrivers and other hand tools
- Soldering iron, solder, and soldering tools (if building battery powered version)

# Installation and Assembly

Assembling the Roast Meter is relatively simple and anyone with a bit of basic tinkering skills should be able to make the Roast Meter. The hardest part is probably cutting the glass, but since you have most likely bought an ample amount then you can afford to break some.

## 3D Print the Case

First choose the right 3D print model by reading the instructions in the /3D Print folder. The base is the same for both the battery and non-battery model. For the top make sure you choose the model which is correct for your requirements. 

NOTE: There is no difference in the measurement performance of the battery vs. non-battery version. The only difference is that with the non-battery version you need to power the meter from an external power source, whereas the battery powered version is powered by the built- in LiPo battery cell. If you are not confident at soldering maybe stick to the non-battery version as it is then pretty plug and play.

NOTE: If you're having the case printed, consider getting 2 of them in case you make a mistake.

![](https://github.com/juztins-lab/roast-meter/blob/main/assets/RM%20Case.jpg)

## Cut and test fit glass in the case lid
**CAUTION**: Wear gloves and eye protection for this step to reduce risk of injury.

NOTE: Some have tried using slide cover slips to avoid this step.  But the cover slips are too thin and will break in use.

- Take a lab slide and measure 25 mm length and mark with a permanent marker on the glass.
- Place the glass on a hard surface and place a ruler (Best is metal) on the glass and score a line in the glass with the Stanley/X-Acto knife.
- Move the slide to the edge of a hard surface right at the score line. Place the metal ruler on top of the slide at the score line. While wearing safety gloves, gently lift the slide to break the glass. You should end up with a piece that is approximately 25 x 25 mm
- Verify the glass fits in the 3D printed top. You may need to lightly sand the case or nip the edges of the glass with the Stanley/X-Acto knife to achieve fit.

<img src="https://github.com/juztins-lab/roast-meter/blob/main/assets/Cut%20Glass.jpg" width=50% height=50%>

## Glue the glass into the case lid

- Place 4 tiny drops of super glue on the 3D printed to, where the glass needs to go.
- With glue less is more; we are really talking about a tiny drop. Keep the glue ~5mm from the sample port hole in the lid to avoid having it intrude on the glass.
- Place the glass carefully so that it is tight on the top corner of the chamfer made for the glass, press firmly and wait for glue to cure.
- Clean the glass to remove any glue residue using isopropyl alcohol.

## Assemble electronics

It's a good idea to connect the electronic components together and test them before installing in the 3D case. The order of the sensor and display components do not matter as they use an I2C bus. Once the components are connected using the QWIIC cables, then connect a USB-C cable to your computer. You should see a power light on the Artemis Thing Plus board.

![](https://github.com/juztins-lab/roast-meter/blob/main/assets/Assemble%20and%20Load%20Code.jpg)

## Installing computer software and uploading code to the Artemis Thing Plus

The Artemis Thing Plus supports the Arduino standard. Refer to the Arduino and Sparkfun websites for detailed instructions or updates.

- Install the Arduino IDE software you downloaded onto your computer using this [guide](https://learn.sparkfun.com/tutorials/installing-arduino-ide)
- Copy the [roast_meter.ino](https://github.com/juztins-lab/roast-meter/blob/main/src/roast_meter.ino) source code file to your computer and open it in the Arduino IDE.
- Install the Board Manager in the IDE using this [guide](https://learn.sparkfun.com/tutorials/artemis-development-with-arduino?_ga=2.2886777.830565863.1676798314-1161989038.1673857417)
- Install the Micro OLED and MAX30101 libraries (ZIP file) you downloaded using this [guide](https://learn.sparkfun.com/tutorials/installing-an-arduino-library)
- Connect to the electronics from within the IDE as follows:
  - From the IDE, select Tools/Board/Sparkfun Apollo 3 boards and choose the "Artemis Thing Plus"
  - Select the COM port on your computer where USB-C cable from the electronics is connected too. From the IDE, select Tools/Port and pick the COM port the USB-C cable going to the electronics is inserted into.
- From the IDE, select Sketch/Verify to compile the software. If all went well, select Sketch/Upload to send the compiled code to the Artemis Thing Plus.

## Test the software

If everything is uploaded correctly, you should see a message on the display to install a sample. Wave your finger or a small piece of paper over the sensor and you should see a number on the display. Now you're ready to install in the case.

## Install electronics in 3D printed lid

- Connect the MAX 30101 sensor and Micro OLED display using the 50mm QWIIC cable.
- Use M3 x 4mm screws to install the components as shown. Tighten the screws gently.

![](https://github.com/juztins-lab/roast-meter/blob/main/assets/RM%20Lid%20CLose%20up.jpg)

## Install electronics in 3D printed base and attach lid

- Connect the Micro OLED display to the Artemis Thing Plus using the 100mm QWIIC cable.
- Use M3 x 4mm screws to install Artemis Thing Plus as shown. Tighten the screws gently.
- Attach the lid to the base using the M3 x 16mm screws. Tighten the screws gently.
- If you are not including the battery option, your Roast Meter is now ready for use! Simply connect it to a USB-C cable which is attached to a power source (computer, external battery or wall wart).

![](https://github.com/juztins-lab/roast-meter/blob/main/assets/RM%20switch%20and%20battery.jpg)
NOTE: The cardboard shield's purpose in this photo is to limit light reflection.  It is optional and not required.

## Internal Battery Option

For convenience, an optional rechargeable battery and power switch can be installed in the Roast Meter. When a USB-C cable attached to a power source is connected, it will both power the Roast Meter and charge the battery. This option requires soldering equipment and skills not discussed here.

- Check that the polarity of the LiPo battery you purchased matches the JST connector on the Artemis Thing Plus. If it doesn't you need to swap the leads on the battery connector. 
  - ****CAUTION**: FAILURE TO DO THIS WILL DAMAGE THE ELECTRONICS**.
  - Gently lift the plastic on the battery's JST connector with the Stanley/X-Acto knife just enough to allow you to pull a power lead free. Do this one at a time and be careful because the plastic is easy to break. Swap and insert the leads back into the battery's JST connector until it clicks.
- Installing the power switch:
  - Cut two strands of wire to 100mm, then strip the ends and tin with solder.
  - Solder one end of each strand into the EN and GND through holes on the Artemis Thing Plus.
  - Solder the other end of each strand to one throw of the switch.
  - Use a multimeter to verify a good circuit, then connect the battery to the Artemis Thing Plus. Verify the switch will power the Roast Meter.
  - Mount the battery into the case using double sided tape or Velcro.
  - Install the switch to the lid using the M2 x 2mm screws, and attach the lid to the base using the M3 x 16mm screws. Tighten the screws gently.


Rev. 1.0 5