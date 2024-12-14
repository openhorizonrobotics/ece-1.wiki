# Simulating Circuits using softwares: Introduction to Tinkercad-  
  
Tinkercad is a free, online platform that provides tools for 3D design, electronics, and coding. It is widely used by beginners, hobbyists, students, and educators to create simple 3D models, simulate electronic circuits, and explore basic programming concepts. We'll be using Tinkercad to simulate basic circuits using components like resistors, LEDs, batteries, Multimeter etc and also to learn the basics of Arduino later in the course.  
Some of the main features of Tinkercad are :  
### Features of Tinkercad Circuit Simulation

- **Virtual Components**: Includes resistors, LEDs, capacitors, transistors, breadboards, and microcontrollers (e.g., Arduino).
- **Real-Time Simulation**: Test circuits without the need for physical components.
- **Pre-Configured Examples**: Learn about electronics through ready-made circuit examples.

You can access Tinkercad by [this](https://www.tinkercad.com/) link.

Once you register, you'll be redirected to the dashboard , which will look like this: 
![dash](https://images.ctfassets.net/jl5ii4oqrdmc/4kc3kwViSvpE125ZdVSB6n/58fa715ade40ab87abc2227d7fe27515/Screenshot_2024-03-12_at_3.44.28_PM.png)  


On this page, click on **CREATE** and then click on **Circuits**  
You will see an interface like this:  
![image](https://github.com/user-attachments/assets/226b7288-c693-4922-948b-ef853c93945f)  

Here you can drag and drop components from the Components menu on the right.  
![image](https://github.com/user-attachments/assets/d5798334-5f10-45a2-9ada-1da17c503cee)  

## Now let's create a basic circuit with a LED and resistor:  
Connect a LED, 9v battery and a resistor in sreies as shown below (press R to change the orientation of components) :  
![image](https://github.com/user-attachments/assets/6a6b8357-42af-49da-bb68-c55bd71393f9)  

### As a general convention, always use Red wires for +ve power connections,and black wires for -ve power connections. That makes it easier to debug when you work on a bigger, more complex circuit.  
![image](https://github.com/user-attachments/assets/0235bc19-7d75-4518-83b7-5c035537ac75)  

Now our basic circuit is ready! Click on start simulation and you'll notice that the LED glows up.
![image](https://github.com/user-attachments/assets/fc012269-4fc9-4bf1-8465-df7295cc9f3e)  

Change the resistance of the Resistor by clicking on it and notice the change in brightness of the LED. You'll notice that once the resistance drops very low, less than 344 ohms, The LED will have a high current indicator:  
![image](https://github.com/user-attachments/assets/041d1604-3886-48e8-a356-82f4ffa73b72)  

So we have to make sure that the current passing through the LED doesn't exceed 20mA.  
We can find the current passing through the LED by Ohm's law . For example for a 1 kilo-ohm resistor, we have -  

### Ohm's Law:
I = V / R

### Substituting the values:
I = 9 / 1000

### Result:
I = 0.009 A or 9 mA

But if we want to monitor the current value continously for different values of reistance, it is more convenient to use a multimeter.  
Connect a multimeter in the circuit as shown below and click on Start Simulation.  
![image](https://github.com/user-attachments/assets/3820a9fe-30bc-4278-b481-00d20f209d8a)  
Now we can easily observe the values of current for varying parameters.  
The important thing to notice here is that the value of current in the multimeter is not accurate according to the Ohm's law. According to Ohm's law, the amomunt of current passing through the LED should be 9mA (as calculated above). But the multimeter reading shows 7.04 mA.  
### This is due to the **internal resistance** of the LED. As the LED is connected in series with the circuit, the internal resistance of the LED will also cause effect on the current passing through it.  
 
I hope you're now familiar with the basics of TinkerCad. You can try out various circuits by including multiple LEDs, potentiometers etc. In the upcoming modules we'll discuss a variety of circuits and simulate them on TinkerCad! 
