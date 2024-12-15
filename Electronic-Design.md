To create and design the electronic circuit, fristly, we have to decide which components we are going to need and use.

For the control of the hardware we are going to use an Arduino UNO which can be replace by an Arduino Mega if we want to add more components. 

<p align="center">
  <img src="https://github.com/vbarcena2020/My_personal_page/blob/master/assets/images/arduinos.jpg?raw=true" width="32.75%">
</p>

The rest of components are six servos per hand, one for each finger and other for the wrist. This 360 servos model we are going to use are the tower pro mg996r.

<p align="center">
  <img src="https://github.com/vbarcena2020/My_personal_page/blob/master/assets/images/servo.jpg?raw=true" width="22.75%">
</p>

Also we have to use a battery to suply the servos with the energy needed.

<p align="center">
  <img src="https://github.com/mpancracio2020/Mecatronica-Proyecto/blob/main/images/battery.png?raw=true" width="22.75%">
</p>

And to connect all the components we use cables and a protoboard.

To visualize the design I use Fritzing and app which allow us create electronic designs, and this is our:

<p align="center">
  <img src="https://github.com/vbarcena2020/My_personal_page/blob/master/assets/images/fritzing_design.png?raw=true" width="42.75%">
</p>


After trying the code with this connection the servos move to slow or doesn't have the strong to move the fingers. This happend because the 5V that gives the arduino to the servos is not enough to move the fingers so to fix it I am gonna add a battery to provaid Voltage to the servos.

So the new design is the following:

<p align="center">
  <img src="https://github.com/vbarcena2020/My_personal_page/blob/master/assets/images/fritzing_design_2.png?raw=true" width="42.75%">
</p>