# PIC18F4580-ELECTRONIC-COMBINATION-VAULT
A secure digital vault door simulation utilizing password sequence verification on a PIC18F4480 microcontroller built via MPLAB X and Proteus.
# 🔐 PIC18F4580 Electronic Combination Vault

## 💡 Overview
The **Electronic Combination Vault** is a digital security lock simulation built on the **PIC18F4580** microcontroller. Users interact with the system via physical push buttons to input a multi-digit passcode sequence, featuring live visual feedback displayed securely on a 16x2 LCD.

---

## 🛠️ Hardware Requirements
* **Microcontroller**: PIC18F4580
* **Display**: 16x2 LCD Module
* **Motor Driver**: L293D IC (for vault latch simulation)
* **Actuator**: DC Motor / Solenoid Latch
* **Indicators**: Red & Green Status LEDs

### Connections
| Pin | Component | Purpose |
| :--- | :--- | :--- |
| **RB0** | Button 1 | Enter '1' Digit |
| **RB1** | Button 2 | Enter '2' Digit |
| **RB2** | Button 3 | Clear / Cancel Key |
| **RB3** | Button 4 | Confirm / Submit Password |
| **RC0 - RC7** | LCD D0 - D7 | 8-bit Data Line Bus |
| **RA0** | LCD RS | Register Select Control Line |
| **RA1** | LCD EN | Enable Control Line |
| **RD0, RD1** | L293D Inputs | Solenoid / Lock DC Motor Latch |
| **RD2 - RD7** | LEDs | Status Warning & Access Indicators |

---

## ⚡ Circuit Diagram

![image alt](https://github.com/annabiju26-alt/PIC18F4580-ELECTRONIC-COMBINATION-VAULT/blob/89ba0466a68846b3902d4600feb8f0f9d0ac73c0/schematic.png.png)


> 💡 **Note:** Save your Proteus screenshot as `schematic.png` and upload it directly into the root directory of this repository for the image to display here automatically.

---

## 🧑‍💻 Code

```c
#pragma config OSC = HS
#pragma config WDT = OFF
#pragma config PBADEN = OFF
#pragma config MCLRE = ON
#pragma config LVP = OFF

#include <xc.h>

// Custom software delay helper function
void delay() {
    for (int i = 0; i < 500; i++)
        for (int j = 0; j < 350; j++);
}

// Sends command instructions to the LCD
void command(int cmd) {
    LATC = cmd;
    LATAbits.LATA0 = 0; // RS = 0 for Command
    LATAbits.LATA1 = 1; // EN Pin High
    delay();
    LATAbits.LATA1 = 0; // EN Pin Low
}

// Sends display data characters to the LCD
void data(int val) {
    LATC = val;
    LATAbits.LATA0 = 1; // RS = 1 for Data
    LATAbits.LATA1 = 1; // EN Pin High
    delay();
    LATAbits.LATA1 = 0; // EN Pin Low
}

// Prints a null-terminated string to the LCD
void lcd_print(char *s) {
    while (*s) data(*s++);
}

void main() {
    ADCON1 = 0x0F;       // Configure all multi-purpose pins as digital I/O
    TRISB = 0xFF;        // Configure Port B as Inputs (Buttons)
    TRISD = 0x00;        // Configure Port D as Outputs (Motor & LEDs)
    TRISC = 0x00;        // Configure Port C as Outputs (LCD Data)
    TRISAbits.TRISA0 = 0; // Configure RA0 as Output (LCD RS)
    TRISAbits.TRISA1 = 0; // Configure RA1 as Output (LCD EN)
    
    LATD = 0;            // Turn off all Outputs on Port D initially
    
    // Initialize LCD: 8-bit mode, display ON, clear display
    command(0x38);
    command(0x0C);
    command(0x01);
    
    lcd_print("ENTER PASSCODE:");
    
    int inputCode = 0;
    int enteredDigits = 0;
    
    while (1) {
        // Check if Button 1 (Digit '1') is pressed
        if (PORTBbits.RB0 == 0) {
            inputCode = (inputCode * 10) + 1;
            enteredDigits++;
            command(0xC0); // Move cursor to the second line
            for (int i = 0; i < enteredDigits; i++) data('*');
            delay(); delay();
        }
        // Check if Button 2 (Digit '2') is pressed
        else if (PORTBbits.RB1 == 0) {
            inputCode = (inputCode * 10) + 2;
            enteredDigits++;
            command(0xC0); // Move cursor to the second line
            for (int i = 0; i < enteredDigits; i++) data('*');
            delay(); delay();
        }
        // Check if Button 3 (Clear/Reset) is pressed
        else if (PORTBbits.RB2 == 0) {
            inputCode = 0;
            enteredDigits = 0;
            command(0x01); // Clear screen
            lcd_print("ENTER PASSCODE:");
            LATD = 0;      // Relock vault/Reset indicators
            delay();
        }
        // Check if Button 4 (Submit Passcode) is pressed
        else if (PORTBbits.RB3 == 0) {
            command(0x01); // Clear screen
            
            // Verification (Correct hardcoded code is "1212")
            if (inputCode == 1212) {
                lcd_print("ACCESS GRANTED");
                LATD = 0x05; // 0000 0101 -> Unlock latch (Motor Active & Green LED)
                delay(); delay();
            } else {
                lcd_print("ACCESS DENIED");
                // Flash red strobe alarm 5 times
                for (int i = 0; i < 5; i++) {
                    LATD = 0xFC; // 1111 1100 -> Red strobe alarm LEDs ON
                    delay();
                    LATD = 0;    // Alarm LEDs OFF
                    delay();
                }
                // Reset state machine parameters
                inputCode = 0;
                enteredDigits = 0;
                command(0x01);
                lcd_print("ENTER PASSCODE:");
            }
        }
    }
}
