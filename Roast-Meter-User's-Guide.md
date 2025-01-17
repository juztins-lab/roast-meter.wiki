<img src="https://github.com/juztins-lab/roast-meter/blob/main/assets/logo.png" width=25% height=25%>

# Introduction
## Why measure roast color?

  Roast color correlates to coffee taste, and along with other data provides a way to corroborate the quality of a coffee.

## Intended use of Roast Meter

- The Roast Meter is intended to be used by casual coffee roasters and coffee consumers to evaluate the color of their coffee for quality purposes.
- The Roast Meter replaces the use of roast color cards and out-dated roast descriptors with something a bit more quantifiable that can be shared with others.

## Limitations

- While the Roast Meter achieves good alignment with reference meters, it is not intended for use in applications requiring high accuracy and precision, such as in a commercial environment.  
- The Roast Meter is not designed to replace a calibrated reference meter, such as a LightTells, Agtron or Roastrite.
- No guarantee is made for the accuracy of the readings from the Roast Meter against reference standards.
- The Roast Meter uses off-the-shelf hardware from Sparkfun Electronics similar to that used in the defunct Roast Vision color meter from Espresso Vision. The software and case are open source and were developed independently from the Roast Vision. And no attempt was made to emulate the readings from the Roast Vision.

## Agtron Gourmet Formula
The formula used in the Roast Meter to generate a reading was created by testing many coffee samples using a number of Roast Meters and Lighttells CM100 reference meters.  Roasts from 50-130 Agtron on the CM100 were tested when creating the formula.  A fine grind at 70 microns burr spacing on a Lagom P64 with MP burrs was used in the sample measurements across all the Roast Meters and the CM100's used in the testing.  

*Note: the Roast Meter requires a fine grind for precision due to the limitations of the sensor hardware.  Also note the CM100 manual doesn't specify a grind size to be used for that meter.  So, the formula used in the Roast Meter does not claim to generate SCA Agtron Gourmet readings due to lack of a defined sample preparation method within the SCA standard.

Additional commentary:

_**The only way to share roast color info with others is to say, "For coffee [A], [D] days after roasting while stored using [S] method, I got a reading of [X] with meter [Y] using the preparation method [Z]".**  Why?  Because regardless of which meter you use, none of them meet an independent reference standard where you could just say, "I got a reference reading of 70 Agtron on my Lighttells, what did you get on your Roastrite?".  Since color meters measure reflectance of coffee, the coffee must be aged, stored, ground, sized, tamped the same way because all those variables affect a meter reading.  But since there is no independent reference standard to develop against, each vendor picks a prep method that allows repeatability with their chosen hardware, tweaks the software to provide a reading they consider to be X on some (arbitrary) scale, and then likely compares it with other vendors meter readings, and finally pronounces their product is compliant with the XYZ scale "standard".  Because Agtron is one of the granddaddies of color meters, many use their scale. But it is still unlikely a reading by two different users of the same coffee will ever be the same, so it's better to share all of the info associated with the reading so an informed comparison can occur._

# General Usage Instructions

Regardless of whether you are calibrating or taking measurements, please follow these general guidelines when using the Roast Meter:
- Power on Roast Meter and allow to stabilize for 3-5 minutes.
- Use it at room temperature with room temperature substances.
- If the sensor glass is dirty, clean with isopropyl alcohol.
- If the substance clumps, consider performing WDT before applying to the sensor.
- Apply enough ground coffee over the sensor so that the 3d printed circle divot is fully covered
- Use a consistent method of tamping the substance before taking a reading
- After taking a reading, remove the substance with a soft bristled brush, and clean with isopropyl alcohol if needed.

# Calibration
Ideally, calibration of each Roast Meter would be done against reference meters and substances.  But since it is an open source and owner-built device this is not possible.  So, calibration is instead achieved by proxy using commonly available reference substances and reference range targets for those substances.  These targets were derived from initial testing with the CM100 and are updated using crowdsourced data from users.

## Reference Sources
- Since each user builds their own Roast Meter, there is no way for them to calibrate against the same central physical source.  So, the goal has been to identify common calibration substances which are consistent, inexpensive, and globally available.
- As of April 2023, the recommended reference substance is:
  - Sodium bicarbonate (e.g. baking soda)
  - This is being used due to inconsistencies found in Hario papers
  - Apply a heaping teaspoon over the sensor (aprox. 5-7g)
  - The target reading objective is around 230 on the display
- Up until March 2023 the reference substance was:
  - Hario V60 untabbed natural (unbleached) filter paper
  - Cut into 16mm (⅝ inch) discs from a single layer of the filter paper
  - 10 discs placed on the sensor and held in place with light pressure
  - The target reading objective is 182-188 on the display

## How to calibrate
- See General Usage Instructions
- Apply the reference substance to the Roast Meter.
- Record the reading on the display.
- Remove the substance and repeat several times to get an average reading.
- Change the variable "ledBrightness" in the "roast\_meter.ino" file up or down 1 number based on the averaged reading. E.g. if the average reading is below the target, increase ledBrightness and vice versa.
- Upload the changed code to the Roast Meter
  - See the software installation section of the assembly manual for detailed instructions
- Repeat the calibration process until the display shows the reference substance is in the target range.

## How often to recalibrate
- As of 2024, there appears to be insignificant drift of the electronics among users.  So there is no recommended schedule for recalibration.

# Taking Coffee Readings

## See General Usage Instructions

## Coffees
- The color will change with the age of a roast and storage conditions. When possible, try to measure a coffee at the same age and storage conditions.
- For roasters, general best practices are to test within 1-2 hours after roasting.  Try to measure at consistent post-roast times.

## Grinders and grind range
Consistent grinding to an appropriate particle size is very important.  There can be a reading difference of 20-25+ for a coffee simply by using different grinder settings on the same grinder.

- The Roast Meter reads reflected light from tamped coffee placed on the sensor glass.
- The grind of a single coffee may cause different Roast Meter readings. There are multiple factors which can cause this:
  - Different grinder burr sets create different particle size distributions, which may lead to different results even if using the same micron size setting
  - Coffee origins, roast levels, storage, and age of roast may influence resulting grind sizes and particle distributions within the same burr set.
- When precise results are needed, sieve ground coffee before measuring. Sieving also helps remove chaff that may affect readings.
- Testing results indicate sieved grind sizes of <500 microns generate repeatable readings on the Roast Meter. This may change as more data comes in.  
- For those that lack sieves or other grind size measuring equipment, grind to as fine a grind as possible and use that setting consistently. (e.g. fine espresso or Turkish grind level). But, do not grind so fine that you start getting clumps.

## Testing
Users can spot check a coffee with one test. But for more precision the following more rigorous procedure is recommended:
- First, see General Usage Instructions
- Obtain several samples of beans from the bag or roast of the coffee to be tested and remove any quakers.
- The amount of coffee per sample needed to cover the sensor will depend on grinder and grind size, but start with 3-5 grams unground coffee.
- Grind each sample, apply it to the sensor and tamp.  Record the reading on the Roast Meter display.
- For each sample remove and reapply the coffee to the Roast Meter several times.  The purpose is to ensure each sample gives the same reading when applied more than once.
- Brush the sample off with a soft bristled brush between each reading.
- Repeat this process for each sample and average all readings to arrive at a final result.

As an example, for each coffee to be tested remove (3) separate samples of 5gr each and put into cups.  Grind a sample and apply to the Roast Meter and take a reading.  Remove the sample back into its cup, reapply and repeat the reading a total of 3 times.  Discard this sample and move to the next one, and repeat.  This example results in an average from 9 readings taken for one coffee.

# Troubleshooting
- Questions about the Roast Meter can be addressed on the Discord channel.
- Report bugs and enhancement requests using GitHub

# References
1) Luther, M. (2023, March 5). Artisan blog: Understanding Roast Color. Artisan Blog. Retrieved April 9, 2023, from [https://artisan-roasterscope.blogspot.com/2023/03/understanding-roast-color.html](https://artisan-roasterscope.blogspot.com/2023/03/understanding-roast-color.html)
2) Münchow, M. (n.d.). Variation analysis of roast colour measurement. CoffeeMind. Retrieved April 9, 2023, from [https://coffee-mind.com/variation-analysis-of-roast-colour-measurement/](https://coffee-mind.com/variation-analysis-of-roast-colour-measurement/)

‌
Rev. 2.0