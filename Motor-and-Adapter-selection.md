## 7.1 MOTOR SIZING CALCULATIONS

Mass of the Train = 0.832 Kg
g = 10 N
μ = Co-efficient of friction of acrylic sheet on rubber= 0.9
μ = Co-efficient of friction of gears = 1.8

Force, F = mgμ
F = 0.832 * 10 * 0.9 
F = 7.488 N
F = 0.7635635 kg cm

Torque, T0 = F * r
T0 = 0.7635635 * 2 cm
T0 = 1.527127
T0 = 1.527127

Gear ratio we took = 1:50
Therefore, T = T0*gear ratio
T = 1.527127*1/50
T = 0.021379778 kg cm

Therefore, the torque is 0.021 kg cm so we used 1000 RPM motor.

Servo calculation

Mass of the pantograph = 0.02 kg
g = 10 N
μ = Co-efficient of friction of acrylic sheet = 0.5

Force, F = mgμ
F = 0.02 * 10 * 0.5
F = 0.1 N

Torque, T = F * r
T = 0.1 * 0.1 m
T = 0.01
T = 0.01 Nm

Therefore, we used Sg90 Servo motor

## 7.2 ADAPTER CALCULATIONS:
POWER VALUE = 2 * pi * (N*T/60)

Therefore, we need 24 W to run DC motor and servo motor. so, we used 12v-2A adapter.