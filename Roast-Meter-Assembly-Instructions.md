![](https://github.com/juztins-lab/roast-meter/blob/main/assets/logo.png)

**Roast Meter Assembly Instructions**

**About The Project**

Starting into home roasting I've quickly realized the importance of a roast meter to evaluate the color of the coffee, this helps you better target different end temperatures / time but retain the same level of color and see how it influences taste.

Here's why:

- Commercial grade roast meters are very expensive
- Chips and sensors are readily available/cheap and easy to get going.
- At the end of the guide, you will have a ~100$ roast meter, that is consistent and can help you get the most out of your roast.

**Getting Started**

- Download the source files
- Get your hardware
- Print your 3D case

**Prerequisites**

Hardware

- [Artemis Thing Plus](https://www.sparkfun.com/products/15574)
- [MAX 30101 Sensor](https://www.sparkfun.com/products/16474)
- [Micro OLED](https://www.sparkfun.com/products/14532)
- (1) [50mm QWIIC Cable](https://www.sparkfun.com/products/14426)
- (1) [100mm QWIIC Cable](https://www.sparkfun.com/products/14427)
- [USB-C to PC Cable](https://www.sparkfun.com/products/14743)

Software

- [Arduino IDE](https://www.arduino.cc/en/software)
- [Micro OLED Library](https://github.com/sparkfun/SparkFun_Micro_OLED_Arduino_Library/archive/refs/heads/main.zip)
- [MAX30101 Library](https://github.com/sparkfun/SparkFun_MAX3010x_Sensor_Library/archive/refs/heads/master.zip)

Misc

- [Lab slides, 1mm thick and 25.4 mm wide](https://www.amazon.com/AmScope-BS-72P-100S-22-Pre-Cleaned-Microscope-Coverslips/dp/B00L1S93PS/ref=sr_1_6?crid=363P8HPSXU7IV&keywords=lab+slides+7105&qid=1678640185&sprefix=lab+slides+7105%2Caps%2C251&sr=8-6)
- (4) M3 x 16mm screws
- (8) M3 x 4mm screws
- Super Glue
- If building the internal battery powered version also needed:
  - [LiPo Battery with JST Connector no bigger then 35 x 25 mm](https://www.amazon.com/Battery-Rechargeable-Lithium-Polymer-Connector/dp/B07BTWMM8H/ref=sr_1_1?crid=3606UD51RUMWA&keywords=lipo+3.7+400mah+jx&qid=1678641789&refresh=1&sprefix=lipo+3.7+400mah+jx%2Caps%2C260&sr=8-1)
  - [5mm slide switch (SS12F15)](https://www.amazon.com/dp/B08H594X92/ref=redir_mobile_desktop?_encoding=UTF8&aaxitk=6791b0967d3006c0d39f902ecaf5c135&content-id=amzn1.sym.7dd77237-72be-4809-b5b5-d553eab7ad9d%3Aamzn1.sym.7dd77237-72be-4809-b5b5-d553eab7ad9d&hsa_cr_id=3406948240101&pd_rd_plhdr=t&pd_rd_r=20d6625e-d387-4249-9877-2d476d60e8de&pd_rd_w=7eRSz&pd_rd_wg=pbMm2&qid=1678642098&ref_=sbx_be_s_sparkle_mcd_asin_1_img&sr=1-2-9e67e56a-6f64-441f-a281-df67fc737124)
  - (2) M2 x 2mm screws
  - Wire for power switch

Tools

- Stanley/X-Acto knife with new blade to score glass for cutting
- Ruler and pen
- Pliers, screwdrivers and other hand tools
- Soldering iron, solder, and soldering tools (if building battery powered version)

**Installation and Assembly**

Assembling the roast meter is relatively simple and anyone with a bit of basic tinkering skills should be able to make the roast meter. The hardest part is probably cutting the glass, but since you have most likely bought an ample amount then you can afford to break some.

3D Print the Case

First choose the right 3D print models. The base is the same for both the battery and non-battery model. For the top make sure you choose the model which is correct for your requirements. NOTE: There is no difference in the measurement performance of the battery vs. non-battery version. The only difference is that with the non-battery version you need to power the meter from an external power source, whereas the battery powered version is powered by the built- in LiPo battery cell. If you are not confident at soldering maybe stick to the non-battery version as it is then pretty plug and play.

(Note; if you're having the case printed, consider getting 2 of them in case you make a mistake.)

![](RackMultipart20230405-1-2j1gik_html_9290721488567ded.jpg)

Cut and test fit glass in the case lid

![](RackMultipart20230405-1-2j1gik_html_27e4330293d7afb7.jpg)

- Take a lab slide and measure 25 mm length and mark with a permanent marker on the glass.
- Place the glass on a hard surface and place a ruler (Best is metal) on the glass and score a line in the glass with the Stanley/X-Acto knife.
- Move the slide to the edge of a hard surface right at the score line. Place the metal ruler on top of the slide at the score line. While wearing safety gloves, gently lift the slide to break the glass. You should end up with a piece that is approximately 25 x 25 mm
- Verify the glass fits in the 3D printed top. You may need to lightly sand the case or nip the edges of the glass with the Stanley/X-Acto knife to achieve fit.

Glue the glass into the case lid

- Place 4 tiny drops of super glue on the 3D printed to, where the glass needs to go.
- With glue less is more; we are really talking about a tiny drop. Keep the glue ~5mm from the sample port hole in the lid to avoid having it intrude on the glass.
- Place the glass carefully so that it is tight on the top corner of the chamfer made for the glass, press firmly and wait for glue to cure.
- Wait for the glue to cure and make sure you clean the glass properly for any residue of glue

Assemble electronics

It's a good idea to connect the electronic components together and test them before installing in the 3D case. The order of the sensor and display components do not matter as they use an I2C bus. Once the components are connected using the QWIIC cables, then connect a USB-C cable to your computer. You should see a power light on the Artemis Thing Plus board.

![](RackMultipart20230405-1-2j1gik_html_6621b47e96f04ea3.jpg)

Installing computer software and uploading code to the Artemis Thing Plus

The Artemis Thing Plus supports the Arduino standard. Refer to the Arduino and Sparkfun websites for detailed instructions or updates.

- Install the Arduino IDE software you downloaded onto your computer.
- Launch the IDE and open the "roast\_meter.ino" file from the src folder on GitHub
- Install the Board Manager in the IDE using this [guide](https://learn.sparkfun.com/tutorials/artemis-development-with-arduino?_ga=2.2886777.830565863.1676798314-1161989038.1673857417)
- Install the Micro OLED and MAX3101 libraries (ZIP file) you downloaded using this [guide](https://learn.sparkfun.com/tutorials/installing-an-arduino-library)
- Connect to the electronics from within the IDE as follows:
  - From the IDE, select Tools/Board/Sparkfun Apollo 3 boards and choose the "Artemis Thing Plus"
  - Select the COM port on your computer where USB-C cable from the electronics is connected too. From the IDE, select Tools/Port and pick the COM port the USB-C cable going to the electronics is inserted into.
- From the IDE, select Sketch/Verify to compile the software. If all went well, select Sketch/Upload to send the compiled code to the Artemis Thing Plus.

Test the software

If everything is uploaded correctly, you should see a message on the display to install a sample. Wave your finger or a small piece of paper over the sensor and you should see a number on the display. Now you're ready to install in the case.

Install electronics in 3D printed lid

![](RackMultipart20230405-1-2j1gik_html_e9d10b2fe0b23fae.jpg)

- Connect the MAX 30101 sensor and Micro OLED display using the 50mm QWIIC cable.
- Use M3 x 4mm screws to install the components as shown. Tighten the screws gently.

Install electronics in 3D printed base and attach lid

![](RackMultipart20230405-1-2j1gik_html_e4d278662202b472.jpg)

- Connect the Micro OLED display to the Artemis Thing Plus using the 100mm QWIIC cable.
- Use M3 x 4mm screws to install Artemis Thing Plus as shown. Tighten the screws gently.
- Attach the lid to the base using the M3 x 16mm screws. Tighten the screws gently.
- If you are not including the battery option, your Roast Meter is now ready for use! Simply connect it to a USB-C cable which is attached to a power source (computer, external battery or wall wart).

Internal Battery Option

For convenience, an optional rechargeable battery and power switch can be installed in the Roast Meter. When a USB-C cable attached to a power source is connected, it will both power the Roast Meter and charge the battery. This option requires soldering equipment and skills.

- Check that the polarity of the LiPo battery you purchased matches the JST connector on the Artemis Thing Plus. If it doesn't you need to swap the leads on the battery connector. Failure to do this will damage the electronics.
  - Gently lift the plastic on the battery's JST connector with the Stanley/X-Acto knife just enough to allow you to pull a power lead free. Do this one at a time and be careful because the plastic is easy to break. Swap and insert the leads back into the battery's JST connector until it clicks.
- Installing the power switch:
  - Cut two strands of wire to 100mm, then strip the ends and tin with solder.
  - Solder one end of each strand into the EN and GND through holes on the Artemis Thing Plus.
  - Solder the other end of each strand to one throw of the switch.
  - Use a multimeter to verify a good circuit, then connect the battery to the Artemis Thing Plus. Verify the switch will power the Roast Meter.
  - Mount the battery into the case using double sided tape or Velcro.
  - Install the switch to the lid using the M2 x 2mm screws, and attach the lid to the base using the M3 x 16mm screws. Tighten the screws gently.

**Users Guide**

Under development.

Rev. 1.0 5