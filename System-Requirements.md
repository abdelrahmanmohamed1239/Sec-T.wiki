## 📋 Requirements

### 💻 Software Requirements

#### 1. Operating System
- **Windows OS** (64-bit recommended)
  - Version: Windows 10/11
  - Note: Optimized for GUI environment

#### 2. Data Collection Module
- **Wireshark**
  - Version: 4.0+
  - Purpose: Network traffic analysis and packet sniffing
  - Download: [Official Site](https://www.wireshark.org/)

#### 3. IDS Frameworks and Packages
- **Suricata NIDS**
  - Version: 7.0+ (Windows 64-bit installer)
  - Source: [Suricata Official Site](https://suricata.io/)
  - Rules: [Emerging Threats Rules](https://rules.emergingthreats.net/)
    - Recommended rules: `iot.rules`, `botnet.rules`

#### 4. Camera Control App
- **Tapo App**
  - Platform: Android (tested on Poco X3 NFC)
  - Version: Latest from Google Play Store
  - Features: Remote monitoring and configuration

#### 5. Camera Streaming Apps
| Application | Purpose | Download |
|-------------|---------|----------|
| **iSpy** | Video surveillance system | [iSpy Official](https://www.ispyconnect.com/) |
| **VLC Media Player** | RTSP streaming | [VLC Official](https://www.videolan.org/) |

---

### 🔧 Hardware Requirements

#### 1. Camera Device
- **Tapo TC70**
  - Type: Pan/Tilt Wi-Fi Camera
  - Network: 2.4GHz (802.11n)
  - Power: 9V DC adapter

#### 2. Desktop PC
| Component | Specification |
|-----------|---------------|
| **OS Architecture** | 64-bit (x64-based) |
| **Processor** | Intel i5/AMD Ryzen 5+ |
| **RAM** | 8GB+ (16GB recommended) |
| **Storage** | 100MB free space for logs |

#### 3. Mobile Device
- **Android Smartphone**
  - Minimum: Android 8.0+
  - Tested: Poco X3 NFC
  - Purpose: Tapo app for camera control

---

### 📌 Notes
- **Network Requirements**:
  - 2.4GHz Wi-Fi network (5GHz not supported by TC70)
  - WPA2/WPA3 encryption recommended
- **Performance**:
  - Suricata memory usage: ~500MB during peak
  - Wireshark storage: 1GB+ free space for PCAP files