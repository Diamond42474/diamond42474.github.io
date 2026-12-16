# LUX Longboard Automation
- [GitHub Repo](https://github.com/Diamond42474/LUX-Longboard-Automation) 

# At a glance
| Property        | Detail                                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Microcontroller | ATtiny85, 8-pin DIP, 8 MHz                                                                                               |
| Memory          | 8 KB flash, 512 B SRAM                                                                                                   |
| Input           | Accelerometer X/Y on ADC2/ADC3 (PB2/PB3)                                                                                 |
| Output          | Two LED channels via Timer0 PWM (OC0A/OC0B)                                                                              |
| Firmware        | C for AVR; separate LEFT and RIGHT builds                                                                                |
| Circuit         | [Circuit Diagram.png](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/Diagrams/Circuit%20Diagram.png) |

# Overview
[LUX Longboard Automation](https://github.com/Diamond42474/LUX-Longboard-Automation) was my first introduction to C and my first introduction to microcontrollers. Over the summer of 2021, I was working at a summer camp in the mountains of California. There wasn't any cell service or anything for three months, so I did a lot of reading. One of those books was [AVR Programming](https://www.oreilly.com/library/view/make-avr-programming/9781449356484/) by Elliot Williams. That book taught me the fundamentals of how microcontrollers work and how registers can be written to and read from to interact with physical circuits. When I got back to college in the Fall I begin working on this project. 
The goal of the project was simple: use an accelerometer to control LED strips that ran along the bottom left and right side of my longboard. As I turned, the lights would react accordingly. I chose the [ATtiny85](https://ww1.microchip.com/downloads/en/DeviceDoc/Atmel-2586-AVR-8-bit-Microcontroller-ATtiny25-ATtiny45-ATtiny85_Datasheet-Summary.pdf) in the 8-pin DIP configuration. Not really sure why I chose this one other than it was small and it was cheap. At the time, I was use to writing code in Java, so 8KB of programmable flash was pretty small. Fortunately, the thing I wanted to create was also pretty small. I put a snippet of code down below so you can take a look, but the flow is pretty simple: 
1. do a little startup sequence blinking between red and blue
2. read the ADC that's hooked up to the accelerometer
3. take the average ADC reading over 32 samples
4. scale it between red and blue depending on if this is the left or right side LED controller
5. write to the PWM pin for blue and red
6. repeat

Looking back on projects like these I think it might be fun to go through and re-write the code. At the time I of course knew very little about C programming and was relatively new to programming in general. 

# Repository map
| File | What it holds |
|---|---|
| [LUX_Automation/LEFT/main.c](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/LUX_Automation/LEFT/main.c) | Left-side controller: startup sequence, main loop, and the Y-based red/blue switch. |
| [LUX_Automation/LEFT/light_automation.c](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/LUX_Automation/LEFT/light_automation.c) | PWM/ADC setup, 32-sample averaging, and the ADC calibration/deadband logic. |
| [LUX_Automation/LEFT/light_automation.h](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/LUX_Automation/LEFT/light_automation.h) | Includes the implementation and declares `lightsSetup()` and `getAverageADC()`. |
| [LUX_Automation/LEFT/pin_defines.h](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/LUX_Automation/LEFT/pin_defines.h) | LED pins, Timer0 channels, and ADC channel selects. |
| [LUX_Automation/LEFT/settings.h](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/LUX_Automation/LEFT/settings.h) | Base colors, averaging size/tick, and ADC thresholds/gains. |
| [LUX_Automation/RIGHT/](https://github.com/Diamond42474/LUX-Longboard-Automation/tree/main/LUX_Automation/RIGHT) | Same five files; only `main.c` swaps the red/blue mapping. |
| [LUX_Automation/LIBRARY/light_automation.c](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/LUX_Automation/LIBRARY/light_automation.c) | Library copy without the calibration/deadband logic (raw ADC values). |
| [Diagrams/Circuit Diagram.png](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/Diagrams/Circuit%20Diagram.png) | Physical circuit diagram. |
| [README.md](https://github.com/Diamond42474/LUX-Longboard-Automation/blob/main/README.md) | Repo overview. |

# How it works
- **Startup:** fades red/blue across 255 steps at 4 ms/step, then holds blue for 500 ms and red for 500 ms.
- **ADC:** reads the accelerometer X/Y on ADC2/ADC3 (PB2/PB3), left-adjusted, with VCC as the reference and a 64 prescaler.
- **Averaging:** 32-sample ring buffer per axis; the buffer updates every 2,048 loop iterations (`TICKS_BETWEEN_ADC_UPDATES`), then `getAverageADC()` returns the averaged values.
- **Calibration:** the LEFT/RIGHT builds map a 6-code window around the idle ADC value in 42-count steps, with hard 0/255 deadbands below/above it; `LIBRARY/` skips this and uses raw ADC values.
- **Output:** Timer0 phase-correct 8-bit PWM (about 15.6 kHz at 8 MHz) drives the two LED channels through `OCR0A`/`OCR0B`.
- **Color logic:** the active switch keys off Y. LEFT: Y < 128 → red off, blue scales down; Y ≥ 128 → blue off, red scales up. RIGHT swaps red and blue. X is read and averaged; the loop's final assignments are keyed off Y, so X does not affect the current output.
- **Build note:** each LEFT/RIGHT folder is self-contained; there is no Makefile or flashing script in the repo.
- **Repo note:** the README still describes motor-voltage sensing; the current code reads the accelerometer after the 2021-11-30 switch.

# Code Snippet

Core startup/main loop from the LEFT build; the full ADC calibration/deadband logic is in `light_automation.c`.

```c
#include <avr/io.h>
#include <util/delay.h>
#include <avr/power.h>
#include "light_automation.h"
#include "pin_defines.h"
#include "settings.h"
void setup()
{
    // Clock
    clock_prescale_set(clock_div_1); //8MHz
    // PWM
    PWM_Config();
    // Pins
    DDRB = (1 << BLUE_PIN) | (1 << RED_PIN); //Set blue and red pins as output
    // Lights
    lightsSetup();
}
void startupSequence()
{
    for (uint8_t ie = 0; ie < 1; ie++)
    {
        for (uint8_t i = 255; i > 0; i--)
        {
            RED_LED = 255 - i;
            BLUE_LED = i;
            _delay_ms(4);
        }
    }
    RED_LED = 0;
    BLUE_LED = 255;
    _delay_ms(500);
    RED_LED = 255;
    BLUE_LED = 0;
    _delay_ms(500);
}
int main(void)
{
    setup();
    startupSequence();
    BLUE_LED = 255;
    while (1)
    {
        
        uint8_t *average = getAverageADC();
        uint8_t X = *(average + 0);
        uint8_t Y = *(average + 1);
        
        //RED_LED = 255 - ((getADC(X_Axis)-70) * 5);
        RED_LED = 255 - X;
        BLUE_LED = 255 - Y;

        if(Y<128){
            RED_LED = 0; // full brightness
            BLUE_LED = 255 - Y * 2;
        }else{
            BLUE_LED = 0;
            RED_LED = Y * 2;
        }
    }
    return 1;
}
```

# "Electrical Schematic"
Block-level view; the image below shows the physical wiring.

![[Circuit Diagram.png]]

Picture of the actual circuit:
![[IMG_3304.jpeg]]
> [!note] No ATtiny85s
> The only thing that's not in this picture is the pair of ATtiny85s. The ATtiny85s go in those 8-pin holders so that I could take them out to flash firmware
# Gallery 
![[66019664077__DB918C95-B21D-4663-9371-ED90BB20969C.jpeg]]

![[IMG_3316.jpeg]]

![[IMG_3287.jpeg]]
