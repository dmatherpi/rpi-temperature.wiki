## Getting Started

So you have purchased the hardware needed as listed in the [Hardware](https://github.com/dmatherpi/rpi-temperature/wiki/Hardware) page and you are ready to start.

First connect the components and power up your Raspberry Pi. I am intending to add instructions of this phase in the future.

Now it's time to get that first temperature reading out of the sensor. A proof of concept and a vital stepping stone before any of the other mini-projects can be embarked on.

### Sensor Reading

Copy down the [read-temperature-print.py](https://github.com/dmatherpi/rpi-temperature/blob/main/read-temperature-print.py) code and save it onto your Raspberry Pi in path you'll be able to find again.
Find your sensors name and edit the code to point to your own sensor.

Run the code in the shell and it should output the temperature to three decimal places.

### Automating Recording the Temperature

Once the ability to measure the temperate from the sensor has been established the next logical step is to record the output. This can be achieved using this file [record-temperature-text-file.py](https://github.com/dmatherpi/rpi-temperature/blob/133907f2a3824411680db38dcf5539fbd4c8f6f0/record-temperature-text-file.py).

### Projects

* [Temperature Reading on Demand](https://github.com/dmatherpi/rpi-temperature/wiki/Projects#project-temperature-reading-on-demand)
* Logging temperature data
* LED frost warning
* LED temperature zone
* Seven segment display
* Online record (csv)
* Mac menu bar
* iOS widget
* Web graph (Google Sheets)