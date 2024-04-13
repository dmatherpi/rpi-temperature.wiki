# Project: Temperature Reading On Demand

The aim of this project is to request the current sensor read out from the Raspberry Pi. The method is to remotely access the Pi via SSH and then to run a script on the pi which gets the reading and returns the value, in a useful way with the units too.

The script used can be found here: [temperature-on-demand.py](https://github.com/dmatherpi/rpi-temperature/blob/main/temperature-on-demand.py).

The script can be run over SSH either within your LAN or via a VPN such as [Tailscale](https://tailscale.com) when looking for the temperature sensor data remotely.

This script can work well with Apple's [Shortcuts](https://support.apple.com/en-gb/guide/shortcuts/welcome/ios) app. The output can be tweaked to give additional text/context such as the units. If you use 'if' statements in [Shortcuts](https://support.apple.com/en-gb/guide/shortcuts/welcome/ios) you can even have custom messages for when temperatures are lower or higher than normal. For example if the temperature is below zero Celsius you can add a little message warning of the risk of ice/frost.

A quick note on Tailscale, there is a great blog post on how it works and can be used over on [Casey Liss' Tailscale Blogpost](https://www.caseyliss.com/2024/3/27/tailscale).