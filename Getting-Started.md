### Getting Started

So you have purchased the hardware needed as listed in the [Hardware](https://github.com/dmatherpi/rpi-temperature/wiki/Hardware) page and you are ready to start.

First connect the components and power up your Raspberry Pi. I am intending to add instructions of this phase in the future.

Now it's time to get that first temperature reading out of the sensor. A proof of concept and a vital stepping stone before any of the other mini-projects can be embarked on.

Copy down the [read-temperature-print.py](https://github.com/dmatherpi/rpi-temperature/blob/main/read-temperature-print.py) code and save it onto your Raspberry Pi in path you'll be able to find again.
Find your sensors name and edit the code to point to your own sensor.

Run the code in the shell and it should output the temperature to three decimal places.