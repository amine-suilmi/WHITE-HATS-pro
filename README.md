# WHITE HATS - Wi-Fi Cracking Simulator

An educational Wi-Fi cracking simulator built for the **WHITE HATS Club** to learn about penetration testing and network security in a safe, simulated environment.

## Features

- **Simulated Network Scanning**: Learn how to discover Wi-Fi networks using `airodump-ng`
- **Handshake Capture**: Practice capturing WPA handshakes with realistic output
- **Deauthentication Attacks**: Understand how deauth attacks work to force handshake captures
- **Password Cracking**: Simulate the password cracking process with `aircrack-ng`
- **Interactive Terminal**: Full command-line interface mimicking real penetration testing tools

## Getting Started

Simply open `index.html` in your web browser to start the simulator.

### Available Commands

- `help` - Display the cheat sheet
- `help scan` - Learn about network scanning
- `help capture` - Learn about handshake capture
- `help deauth` - Learn about deauthentication attacks
- `help crack` - Learn about password cracking
- `ip addr` - Display network configuration
- `iwconfig` - Display wireless configuration
- `sudo airmon-ng start wlan0` - Enable monitor mode
- `sudo airmon-ng stop wlan0mon` - Disable monitor mode
- `sudo airodump-ng wlan0mon` - Scan for networks
- `sudo airodump-ng -w <name> -c <ch> --bssid <BSSID> wlan0mon` - Capture handshake
- `sudo aireplay-ng --deauth 0 -a <BSSID> wlan0mon` - Launch deauth attack
- `aircrack-ng <name>-01.cap -w rockyou.txt` - Crack password

## Educational Purpose

This simulator is designed for educational purposes only. It teaches the theoretical and practical steps involved in Wi-Fi penetration testing without using any real networks.

## Disclaimer

This tool is for **educational purposes only**. Unauthorized access to computer networks is illegal. Always obtain proper authorization before conducting any security testing.

## License

MIT License - Feel free to share and modify for educational purposes.
