<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Motor Selection and Adapter Selection</h1><h2>Motor Selection</h2><p>The cradle motion is achieved using a four-bar linkage mechanism driven by a 60 RPM DC geared motor. The motor was selected based on the load acting on the cradle and the torque required to produce smooth oscillatory motion.</p><h3>Given Data</h3><ul><li><p>Mass of cradle assembly = 2.5 kg</p></li><li><p>Gravitational acceleration = 9.81 m/s²</p></li><li><p>Crank radius = 25 mm = 0.025 m</p></li><li><p>Factor of Safety (FOS) = 1.5</p></li></ul><h3>Force Calculation</h3><p>Weight of cradle assembly:</p><p>W = m × g</p><p>W = 2.5 × 9.81</p><p>W = 24.53 N</p><p>Considering approximately 20% of the load contributes to the oscillating motion,</p><p>F = 0.2 × 24.53</p><p>F = 4.91 N</p><h3>Torque Calculation</h3><p>Torque required:</p><p>T = F × r</p><p>T = 4.91 × 0.025</p><p>T = 0.123 N·m</p><p>Applying Factor of Safety:</p><p>Tdesign = 0.123 × 1.5</p><p>Tdesign = 0.185 N·m</p><h3>Selected Motor</h3>
Parameter | Value
-- | --
Motor Type | DC Geared Motor
Rated Speed | 60 RPM
Operating Voltage | 12 V
Rated Current | 500 mA
Available Torque | 0.3 N·m
Required Torque | 0.185 N·m

<p>A 12 V, 2 A DC adapter is selected since it can safely supply the required current for the ESP32, sensors, communication module, and motor while ensuring reliable operation.</p></body></html><!--EndFragment-->
</body>
</html>