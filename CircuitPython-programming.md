# What is CircuitPython?

CircuitPython is a programming language designed to simplify experimenting and learning to code on low-cost microcontroller boards. (quote from [Circuipython.org](https://circuitpython.org/)). It is developed and maintain by [Adafruit](https://www.adafruit.com/). 

Main idea is that anybody is able to very quickly iterate with code development. Code file can be opened with most of the text editors and code is not compiled, but interpreted. 

## How board with CPY works?

There are 3 states which board can operate:
- ROM bootloader mode
- update CPY fw mode
- normal mode

If you **press and hold BOOT** button and then **press RESET** button, you will enter into **ROM bootloader mode**, which is same as for uploading Arduino code.

If you **double tap RESET** button, you will enter into **update CPY fw mode**. _Note: if this is not working at your board, you must flash **combined.bin** first!_

If you **turn on the board/plug USB cable in/press RESET** button, board will enter normal mode and it will run _**code.py**_

## How to flash Maker badge board?

