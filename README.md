# WHITE HATS - Wi-Fi Cracking Simulator Pro

A professional, educational Wi-Fi cracking simulator designed for the **WHITE HATS Club** to learn penetration testing and network security in a safe, simulated environment.

## 🎯 Overview

WHITE HATS is an interactive terminal-based simulator that teaches the fundamental concepts of Wi-Fi penetration testing. It provides a realistic interface that mimics real penetration testing tools while remaining completely safe and educational.

## ✨ Features

### Core Functionality
- **Network Scanning**: Discover Wi-Fi networks using simulated `airodump-ng`
- **Handshake Capture**: Practice capturing WPA handshakes with realistic output
- **Deauthentication Attacks**: Understand how deauth attacks force handshake captures
- **Password Cracking**: Simulate the password cracking process with `aircrack-ng`
- **Real-time Status Monitoring**: Track monitor mode, capture status, and adapter state

### Professional UI/UX
- **Modern Dark Theme**: Professional cybersecurity aesthetic with cyan and magenta accents
- **Interactive Sidebar**: Quick command access and workflow guidance
- **Live Status Panel**: Real-time system status updates
- **Command Counter**: Track your learning progress
- **Responsive Design**: Works on desktop and tablet devices
- **Smooth Animations**: Professional transitions and visual feedback

## 🚀 Getting Started

### Quick Start
1. Open `index.html` in your web browser
2. Type `help` to view the cheat sheet
3. Follow the workflow: Monitor → Scan → Capture → Deauth → Crack

### Available Commands

#### System Commands
```bash
help                    # Display the cheat sheet
help scan              # Learn about network scanning
help capture           # Learn about handshake capture
help deauth            # Learn about deauthentication attacks
help crack             # Learn about password cracking
ip addr                # Display network configuration
iwconfig               # Display wireless configuration
clear                  # Clear the terminal
exit                   # Exit the simulator
```

#### Monitor Mode
```bash
sudo airmon-ng start wlan0          # Enable monitor mode
sudo airmon-ng stop wlan0mon        # Disable monitor mode
sudo airmon-ng check kill           # Kill conflicting processes
```

#### Network Scanning
```bash
sudo airodump-ng wlan0mon           # Scan for available networks
```

#### Handshake Capture
```bash
sudo airodump-ng -w <name> -c <ch> --bssid <BSSID> wlan0mon
# Example:
sudo airodump-ng -w home -c 6 --bssid 12:34:56:78:90:AB wlan0mon
```

#### Deauthentication Attack
```bash
sudo aireplay-ng --deauth 0 -a <BSSID> wlan0mon
# Example:
sudo aireplay-ng --deauth 0 -a 12:34:56:78:90:AB wlan0mon
```

#### Password Cracking
```bash
aircrack-ng <name>-01.cap -w rockyou.txt
# Example:
aircrack-ng home-01.cap -w rockyou.txt
```

## 📚 Learning Workflow

The simulator guides you through a realistic penetration testing workflow:

1. **Start Monitor Mode** - Enable wireless interface monitoring
   ```bash
   sudo airmon-ng start wlan0
   ```

2. **Scan Networks** - Discover available Wi-Fi networks
   ```bash
   sudo airodump-ng wlan0mon
   ```

3. **Capture Handshake** - Target a specific network and capture the WPA handshake
   ```bash
   sudo airodump-ng -w home -c 6 --bssid 12:34:56:78:90:AB wlan0mon
   ```

4. **Deauth Clients** - Force clients to reconnect (captures handshake)
   ```bash
   sudo aireplay-ng --deauth 0 -a 12:34:56:78:90:AB wlan0mon
   ```

5. **Crack Password** - Attempt to crack the captured handshake
   ```bash
   aircrack-ng home-01.cap -w rockyou.txt
   ```

## 🔐 Security & Ethics

### Educational Purpose Only
This simulator is designed exclusively for educational purposes. It teaches theoretical and practical concepts without using any real networks.

### Disclaimer
- **Unauthorized access** to computer networks is **illegal**
- Always obtain **proper authorization** before conducting any security testing
- Use this tool only in controlled, educational environments
- Respect privacy and legal boundaries

## 🛠️ Technical Details

### Technology Stack
- **Frontend**: Vanilla HTML5, CSS3, JavaScript ES6+
- **Architecture**: Single-page application (SPA)
- **Styling**: Custom CSS with CSS variables for theming
- **Compatibility**: Modern browsers (Chrome, Firefox, Safari, Edge)

### Simulated Networks
The simulator includes 6 pre-configured networks for practice:
- MyWiFi (WPA2, Channel 2)
- GuestNet (WPA, Channel 11)
- FreeWiFi (OPEN, Channel 6)
- OfficeNet (WPA2, Channel 1)
- Cafe_5G (WPA2, Channel 36)
- HotelWiFi (WPA, Channel 9)

## 📋 System Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- No installation required
- Works offline (no internet connection needed)
- Responsive design for desktop and tablet

## 🎓 Educational Value

### What You'll Learn
- Wi-Fi network structure and terminology
- Monitor mode and packet capture concepts
- WPA/WPA2 handshake process
- Deauthentication attack mechanics
- Dictionary-based password cracking
- Penetration testing workflow
- Command-line interface usage

### Best Practices
- Start with the help system to understand each step
- Practice the workflow multiple times
- Understand the "why" behind each command
- Use this as a foundation for deeper security learning

## 📝 Version History

### v1.0 (Current)
- Initial professional release
- Enhanced UI with modern design
- Real-time status monitoring
- Improved command parsing
- Comprehensive help system
- Responsive design

## 🤝 Contributing

This project is maintained for the WHITE HATS Club. For suggestions or improvements, please contact the club leadership.

## 📄 License

MIT License - Educational use only. See LICENSE file for details.

## ⚠️ Important Notes

1. **This is a simulation** - All network data is fake and pre-configured
2. **No real networks are harmed** - The simulator uses no actual wireless interfaces
3. **Educational tool** - Designed to teach concepts, not to attack real networks
4. **Legal compliance** - Always follow local laws and obtain authorization

## 🔗 Resources

- [Aircrack-ng Official Documentation](https://www.aircrack-ng.org/)
- [IEEE 802.11 Standards](https://en.wikipedia.org/wiki/IEEE_802.11)
- [WPA/WPA2 Security](https://en.wikipedia.org/wiki/Wi-Fi_Protected_Access)
- [Penetration Testing Guide](https://www.owasp.org/)

---

**WHITE HATS Club** - Learning Security Through Simulation

*For educational purposes only. Use responsibly.*
