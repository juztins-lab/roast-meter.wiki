<img src="https://github.com/juztins-lab/roast-meter/blob/main/assets/logo.png" width=25% height=25%>

# NOTE: This Guide is still under development


# Introduction
  ## Why measure roast color?
    * Roast color correlates to coffee taste, and along with other data provides a way to corroborate the quality of a coffee.
  ## Intended use of Roast Meter
    * The Roast Meter is intended to be used by coffee roasters and coffee consumers to evaluate and improve the coffee they use.
    - The Roast Meter replaces the use of roast color cards and out-dated roast descriptors with something more quantifiable that can be shared with others.
# General Usage Instructions
  * Regardless of whether you are calibrating or taking measurements, please follow these general guidelines when using the Roast Meter
    - Power on Roast Meter and allow to stabilize for 3-5 minutes.
    - Use it at room temperature with room temperature substances.
    - If the sensor glass is dirty, clean with isopropyl alcohol.
    - If the substance clumps, consider WDT before applying to the sensor.
    - Apply enough of the substance to be measured to the sensor well so that the red LED light can no longer be seen
    - Use a consistent method of tamping the substance before taking a reading
    - After taking a reading, remove the substance with a soft bristle brush, and clean with isopropyl alcohol if needed.
# Calibration Methods
  - Reference Sources
    - Efforts are underway to find consistent, inexpensive and globally available reference substances for the Roast Meter.
    - As of April 2023 the current reference substance and target is:
      - Hario V60 unbleached filter paper
      - Cut into 15mm (⅝ inch) discs
      - 10 discs placed on the sensor
      - The target reading objective is 182-188 on the display
  - How to calibrate
    - See General Usage Instructions
    - Apply the reference substance to the Roast Meter.
    - Record the reading on the display.
    - Remove the substance and repeat several times to get an average reading.
    - Change the variable "ledBrightness" in the "roast\_meter.ino" file up or down 1 number based on the averaged reading. E.g. if the average reading is below the target, increase ledBrightness and vice versa.
    - Upload the changed code to the Roast Meter
      - See the software installation section of the assembly manual for detailed instructions
    - Repeat the calibration process until the display shows the reference substance is in the target range.
  - How often to recalibrate
    - TBD
# Taking Coffee Readings
  - See General Usage Instructions
  - Coffees
    - The color will change with the age of a roast. When possible, try to measure a coffee at the same age.
    - For roasters, it is recommended you test within 1-2 hours after roasting.
  - Grinders and grind range
    - The Roast Meter reads reflected light from tamped coffee placed on the sensor glass.
    - The grind of a single coffee may cause different Roast Meter readings. There are multiple factors which can cause this:
      - Different grinder burr sets create different particle size distributions, which may lead to different results even if using the same micron size setting
      - Coffee origins, roast levels, and age of roast may influence resulting grind sizes and particle distributions within the same burr set.
    - When precise results are needed, sieve ground coffee before measuring. Sieving also helps remove chaff that may affect readings.
    - Initial results as of April 2023 indicate 300-500 microns as a grind range that generates repeatable readings on the Roast Meter. This may change as more data comes in.
  - Testing
    - Users can spot check a coffee with one test. But for more precision the following more rigorous procedure is recommended
    - Obtain several samples of beans from the coffee to be tested and remove any quakers.
    - The amount of coffee per sample needed to cover the sensor will depend on grinder and grind size, but start with 3-5 grams.
    - Grind each sample, apply it to the sensor and tamp.
    - Test each sample several times, brushing the previous sample off with a soft bristled brush between each reading
    - Repeat this process for each sample and average all readings to arrive at a final result.
# Troubleshooting
  - Questions about the Roast Meter can be addressed on the Discord channel.
  - Report bugs and enhancement requests using GitHub
# References
  - [https://artisan-roasterscope.blogspot.com/2023/03/understanding-roast-color.html](https://artisan-roasterscope.blogspot.com/2023/03/understanding-roast-color.html)
  - [https://coffee-mind.com/variation-analysis-of-roast-colour-measurement/](https://coffee-mind.com/variation-analysis-of-roast-colour-measurement/)

Rev. 1.0 3