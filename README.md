# Medicine Reminder System using PIC16F887

## Overview
This project is a medicine reminder system developed using the PIC16F887 microcontroller. It reminds users to take medicine at the scheduled time using a Real-Time Clock (RTC), LCD, buzzer, and LED.

## Features
- Real-time clock using DS1307 RTC
- Set medicine reminder using keypad
- LCD displays current time and reminder
- Buzzer and LED alert
- Push button to stop alarm
- Embedded C programming

## Hardware Used
- PIC16F887
- DS1307 RTC
- 16x2 LCD
- 3x4 Keypad
- Buzzer
- LED
- Push Button

## Software Used
- MPLAB X IDE
- XC8 Compiler
- Proteus
- Embedded C

## Project Flow
1. Initialize peripherals.
2. Read current time from RTC.
3. Display time on LCD.
4. Compare current time with reminder time.
5. Activate buzzer and LED when the reminder time matches.
6. Stop alarm when the user presses the button.

## Future Improvements
- Multiple medicine reminders
- GSM/SMS notifications
- IoT monitoring
- Mobile application integration
