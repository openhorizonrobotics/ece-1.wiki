# Arduino UNO

**Arduino UNO** is a microcontroller board based on the **ATmega328P**. It has:

- 14 digital input/output pins (of which **6 can be used as PWM outputs**)
- 6 analog inputs
- A **16 MHz crystal oscillator**
- A **USB connection**
- A **power jack**
- An **ICSP header** (In-Circuit Serial Programming header)
- A **reset button**  

![Arduino_UNO_board](https://github.com/user-attachments/assets/28c2e3ac-0851-455c-8e57-2c7c07e4ba85)


It contains everything needed to support the microcontroller; simply connect it to a computer with a USB cable or power it with an AC-to-DC adapter or battery to get started.

You can **tinker with your UNO** without worrying too much about doing something wrong—**worst case scenario**, you can replace the chip for a few dollars and start over again. It is the perfect board to get familiar with electronics and coding.   


# Arduino UNO Board Components  
 
![Board Pins](https://github.com/user-attachments/assets/97dcb0cb-8bf9-4fd8-95e3-4bf8bd306603)



## 1. Power USB

**Label:** Power USB  
Arduino board can be powered by using the USB cable from your computer. All you need to do is connect the USB cable to the USB connection **(1)**.



## 2. Barrel Jack

**Label:** Power (Barrel Jack)  
Arduino boards can be powered directly from the AC mains power supply by connecting it to the Barrel Jack **(2)**.



## 3. Voltage Regulator

**Label:** Voltage Regulator  
The voltage regulator controls and stabilizes the voltage given to the Arduino board. It ensures safe DC voltages are supplied to the processor and other components.



## 4. Crystal Oscillator

**Label:** Crystal Oscillator  
Helps Arduino deal with time-based operations. The frequency of the oscillator is **16 MHz**, printed as `16.000H9H` on the board.



## 5. Arduino Reset

**Label:** Arduino Reset  
You can reset your Arduino board (restart your program) in two ways:
1. Using the **reset button (17)** on the board.
2. Connecting an external button to the **RESET pin (5)**.



## 6. Pins (3.3V, 5V, GND, Vin)

- **3.3V (6)** – Supplies 3.3V output.
- **5V (7)** – Supplies 5V output.
- **GND (8)** – Ground pins. Multiple available on the board.
- **Vin (9)** – Input voltage to power the board from an external source (like AC adapter).



## 7. Analog Pins

**Label:** Analog Pins  
Arduino UNO has 6 analog input pins: **A0 to A5**.  
These read analog signals (e.g., from sensors) and convert them to digital values for processing.



## 8. Main Microcontroller

**Label:** Main Microcontroller (11)  
This is the brain of the board – an **Atmel IC** (usually ATmega328P).  
Each Arduino board may have a different microcontroller, so it's important to know which IC is on your board.



## 9. ICSP Header

**Label:** ICSP Pin (12)  
Stands for **In-Circuit Serial Programming**. It includes:  
- **MOSI, MISO, SCK, RESET, VCC, GND**  
Used for programming the microcontroller or SPI communication.



## 10. Power LED Indicator

**Label:** Power LED  
Lights up when the board is powered correctly. If it doesn’t light up, check your power source or connection.



## 11. TX and RX LEDs

**Label:** TX/RX LEDs (13)  
- **TX (Transmit)** – Flashes when data is sent.
- **RX (Receive)** – Flashes when data is received.  
Located near digital pins **0 (RX)** and **1 (TX)**.



## 12. Digital I/O Pins

**Label:** Digital I/O (15)  
UNO has **14 digital pins**, numbered **0–13**.  
- **Pins with `~`** support **PWM output** (Pulse Width Modulation).
- Can be configured as **input** or **output**.



## 13. AREF (Analog Reference)

**Label:** AREF  
Stands for **Analog Reference**.  
Used to set an external reference voltage (0–5V) for analog inputs.




