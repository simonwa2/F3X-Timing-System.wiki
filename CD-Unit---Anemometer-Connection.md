The CD unit supports two models of anemometer for wind direction and speed reporting.  The anemometer either plugs directly into the CD unit, or is connected wirelessly via the Wind Unit.  Direct connection details are below.

Connection is via a 6 pin mini DIN plug:


![](https://github.com/simonwa2/F3X-Timing-System/blob/master/images/Mini_DIN_6_Connector.jpg)

_**Be careful to connect to the correct pins for your anemometer type.  An incorrect connection may damage the anemometer or the CD unit.**_

## Davis 6410

https://www.davisinstruments.com/product_documents/weather/spec_sheets/6410_SS.pdf

**Wire connection to plug pins:**
* Red (Ground) - 3
* Green (Direction) - 2
* Black (Speed) - 6
* Yellow (+3.3V) - 4

## Peet Bros Ultimer Pro

https://www.peetbros.com/shop/custom.aspx?recid=14

**Wire connection to plug pins:**
* Red (Ground) - 3
* Green (Direction) - 1
* Black (Ground) - 3
* Yellow (Speed) - 5

## CD Unit Configuration

With the anemometer plugged into the CD unit, it should be enabled from the System Settings menu.  Under Anemometer select "Internal Davis" or "Internal Peet".  Also select the units to use for wind speed (m/s, kph, knots, or mph) and the averaging time for displaying speed and direction.  Long averaging times smooth out the readings.

The CD unit monitors the wind speed and direction and reports against the FAI standards for F3F contests.  An alarm is raised if the wind exceeds the FAI limits.

