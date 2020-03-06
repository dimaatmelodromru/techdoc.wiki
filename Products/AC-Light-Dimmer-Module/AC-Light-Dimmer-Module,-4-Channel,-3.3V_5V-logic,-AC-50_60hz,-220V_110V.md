## About [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer)

![](AC-Light-Dimmer-Module-1-ch-3.3V_5V-logic-AC-50_60hz-220V_110V_1.jpg)

A [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) lets you control the amount of electrical power supplied to a 110/220V AC circuit in a very efficient way. Dimmers are used, e.g., to tune the brightness of electric lighting or control speed of an AC electric motor, etc. 
Whereas in a low-voltage circuit, you could use a potentiometer for a similar purpose, in a high-power circuit, it is ineffective, as potentiometer dissipates the extra electrical power in the form of heat. At the same time, a dimmer takes as much electrical power from a source as needed. This efficiency is achieved by using a powerful logically-controlled semiconductor component, Triac, that opens, i.e., becomes conducive for specific parts of time when the source AC voltage passes certain parts of its periodical change, for example, from 0 to 1/2 of its maximum voltage, and breaks the circuit when the voltage passes its higher-value phase.

![](images/AC-Light-Dimmer-Module-3.3V_5V-logic-AC-50_60hz-220V_110V_2.jpg)

*Waveform of the output voltage of a thyristor dimmer set for 60 volts RMS output, with 120 V input. The red trace shows the output device switching on about 5.5 ms after the input (blue) voltage crosses zero. Switching the thyristor on earlier in each half cycle gives a higher output voltage and brighter lights.*

Lately, dimmers have become a popular component of smart home systems. For example, when you need to change the light brightness smoothly. The lamp is slowly turning ON or OFF, creating a comfortable atmosphere. Dimmer works most effectively with incandescent and ***dimmable*** LED lamps. It gets less stable with low brightness dimmable LED lamps, but with moderate and high brightness, it will perform a solid job. Note that luminescent lamps (gas discharge lamps) and any devices powered through impulse AC/DC adaptors and some other types of electrical devices and circuits do not support dimming.

## Features

High-voltage part of a [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) is ***galvanically isolated*** from the control (logic) part, to exclude any possibility of high voltage propagation to a microcontroller or, even worse, to user controls.

The logical level is tolerant of 5V and 3.3V; therefore, it can be connected to any microcontroller with 5V or 3.3V level logic.

This module has 2 independent dimmers.

## Connection

A [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) communicates with a microcontroller via two digital pins **for each of its 4 dimmers**. First (Zero) informs the microcontroller of AC voltage passing zero 100 (for a 50Hz power source) or 120 (for a 60Hz power source) times every second, generating an interrupt in the microcontroller. Second (DIM/PSM) allows the microcontroller to turn the power supplied to a connected AC circuit ON and OFF.

Note that Zero must be connected to a designated microcontroller pin (which could be different for various microcontrollers like Uno, Nano, Leonardo, Mega, etc.) since it must be a pin that can generate an interrupt in the microcontroller.
<table style="border-collapse: separate;
  border-spacing: 0;
  padding: 5px;">
    <tbody>
    <tr style="background-color: lightblue">
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;"><b>Board</b></td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2"><b>INPUT Pin <br>Zero Cross</b></td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2"><b> OUTPUT Pin</b> </td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">Leonardo</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D7 (NOT CHANGABLE)</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D0-D6, D8-D13</td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">Mega</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D2 (NOT CHANGABLE)</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D0-D1, D3-D70</td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" >UNO<br>NANO</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D2 (NOT CHANGABLE)</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D0-D1, D3-D20</td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">ESP8266</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >D1(IO5)</li>
                <li >D5(IO14)</li>
                <li >D7(IO13)</li>
            </ul>
        </td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >D2(IO4)</li>
                <li >D6(IO12)</li>
                <li >D8(IO15)</li>
            </ul>
        </td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >D0(IO16)</li>
                <li >D2(IO4)</li>
                <li >D6(IO12)</li>
                <li >D8(IO15)</li>
            </ul>
        </td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >D1(IO5)</li>
                <li >D5(IO14)</li>
                <li >D7(IO13)</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">ESP32</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >4(GPI36)</li>
                <li >5(GPI39)</li>
                <li >8(GPO32)</li>
                <li >10(GPI025)</li>
                <li >12(GPIO27)</li>
                <li >14(GPIO12)</li>
                <li >21(GPIO7)</li>
                <li >24(GPIO2)</li>
                <li >26(GPIO4)</li>
                <li >28(GPIO17)</li>
                <li >30(GPIO18)</li>
                <li >33(GPIO21)</li>
                <li >36(GPIO22)</li>
            </ul>
        </td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >6(GPI34)</li>
                <li >7(GPI35)</li>
                <li >9(GP033)</li>
                <li >11(GPIO26)</li>
                <li >13(GPIO14)</li>
                <li >16(GPIO13)</li>
                <li >23(GPIO15)</li>
                <li >25(GPIO0)</li>
                <li >27(GPIO16)</li>
                <li >29(GPIO5)</li>
                <li >31(GPIO19)</li>
                <li >35(GPIO1)</li>
                <li >37(GPIO23)</li>
            </ul>
        </td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >8(GPO32)</li>
                <li >10(GPIO25)</li>
                <li >12(GPIO27)</li>
                <li >14(GPIO12</li>
                <li >23(GPIO15)</li>
                <li >25(GPIO0)</li>
                <li >27(GPIO16)</li>
                <li >29(GPIO5)</li>
                <li >31(GPIO19)</li>
                <li >34(GPIO3)</li>
                <li >36(GPIO22)</li>
            </ul>
        </td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">
            <ul style="list-style-type: none; margin-left: -30px;">
                <li >9(GP033)</li>
                <li >11(GPIO26)</li>
                <li >13(GPIO14)</li>
                <li >16(GPIO13)</li>
                <li >24(GPIO2)</li>
                <li >26(GPIO4)</li>
                <li >28(GPIO17)</li>
                <li >30(GPIO18)</li>
                <li >33(GPIO21)</li>
                <li >35(GPIO1)</li>
                <li >37(GPIO23)</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;">Arduino M0 <br>Arduino Zero</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D7 (NOT CHANGABLE)</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D0-D6, D8-D13</td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;"> Arduino Due</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2"> D0-D53</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">D0-D53 </td>
    </tr>
    <tr>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;"> STM32 <br> Black Pill
            <br> Blue Pill <br> Etc...</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2"> PA0-PA15, PB0-PB15
            <br> PC13-PC15</td>
        <td style="border: 1px solid #bbb; border-bottom: 1px solid #bbb; padding: 10px 15px 10px 15px;" colspan="2">PA0-PA15, PB0-PB15
            <br> PC13-PC15</td>
    </tr>
    </tbody>
</table>

## Software

 With Arduino IDE, you can control a RobotDyn AC Dimmer module with our specially developed and maintained RBDdimmer.h library, which uses external interrupts and process time interrupts. It greatly simplifies the development of your code and helps you focus on essentials. Obviously, you can control multiple [RobotDyn Dimmer Modules](https://robotdyn.com/catalogsearch/result/?q=dimmer) with just one microcontroller.

[Download RBDDimmer.h](https://github.com/RobotDynOfficial/RBDDimmer/archive/master.zip) library and a few browse the examples provided in the `**Documents**` folder from our [GitHub repository](https://github.com/RobotDynOfficial/RBDDimmer) or [clone it](https://github.com/RobotDynOfficial/RBDDimmer.git). We are constantly updating our library, so we recommend to check or subscribe for the repository updates or subscribe to our newsletter.

## More Useful Examples

[Web-based light dimmer](https://www.hackster.io/primiano-tucci/web-based-light-dimmer-60edec)
[Remote-Control Light Dimmer](https://dmitry.gr/?r=05.Projects&proj=06.%20RC%20dimmer)


```
***ATTENTION:***
We do not recommend to use a [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer) with normal LEDs (Notice: dimmable LED lamps ***can** indeed be used with a [RobotDyn AC Dimmer Module](https://robotdyn.com/catalogsearch/result/?q=dimmer)), luminescent lamps or any other lamps with built-in brightness regulator!
```