# 4-Wire Test Fixture

This simple PCB project provides a standard and flexible test fixture 
  for performing 4-point resistance measurements
  with a current source and voltmeter (e.g. K6221 and K2182A, or CS580 and SR860).
  

![3D Board View](low_thermal_4wire_3D.png)

Pad/connection points are provided for a DUT:  

- 1206 resistor footprint  
- 1/4 W through-hole resistor  
- 3 W through-hole resistor

Also included is a direct short between the I+ and I- terminals for measurement of a milli-ohm Cu trace feature.
This short can be scratched away with an X-ACTO knife if you wish to install your own DUT.

## Thermal voltages
In some precision resistance measurements, elimination of any thermal voltages is critical,
  and so electrical contact between dissimilar metals --
  which can give rise to the Seebeck effect and a measureable voltage in the presence of a thermal gradient --
  is to be avoided.
Therefore, the binding post cutouts are designed to accommodate the Pomona Electronics 3770 Tellerium-Copper binding posts
  with direct mechanical connection to the Copper pads of the PCB.
This eliminates the need for a solder joint.
Of course, soldering a DUT onto the provided pads could also be problematic.
A DUT can be installed directly across the terminals of the I+ and I- binding posts.

