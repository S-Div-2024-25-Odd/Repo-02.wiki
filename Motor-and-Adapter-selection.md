## 7.1 MOTOR SIZING CALCULATIONS

Mass of the Train = 0.832 Kg

g = 10 N

μ = Co-efficient of friction of acrylic sheet on rubber= 0.9

μ = Co-efficient of friction of gears = 1.8

Force, F = mgμ 

F = 0.832 * 10 * (0.9+1.8)

F = 22.464 N 

F = 2.2906905 kg cm

Torque, T0 = F * r

T0 = 2.2906905 * 2 cm

T0 = 4.581381 kg cm


Gear ratio we took = 1:40 Therefore,

T = T0*gear ratio 

T = 4.581381/40 

T = 0.114534525 kg cm

Therefore, the torque is 0.114534525 kg cm, so we used 1000 RPM motor.

***


Servo calculation

Mass of the pantograph = 0.02 kg 

g = 10 N 

μ = Co-efficient of friction of acrylic sheet = 0.5

Force, F = mgμ 

F = 0.02 * 10 * 0.5 

F = 0.1 N

F = 0.0101971621 kg

Torque, T = F * r 

T = 0.0101971621 kg * 1 cm

T = 0.0101971621 kg cm

Therefore, we used Sg90 Servo motor


## 7.2 ADAPTER CALCULATIONS:
DC motor

POWER VALUE = 2 * pi * (N*T/60)

= 2**pi*(1000*0.114/60)

= 11.93 W


Therefore, we need 11.93 W of power. So, we used 12V - 2A adapter. 
We used 1A more because servo motor and DC motor both are connected with this adapter.
We are using l298n Motor driver. Therefore, we can take 5V-2A from it to run servo motor.
***

***
