Here's your **GitHub Wiki** content formatted professionally with clear structure and Markdown syntax:

```markdown
# 📚 Lightweight IDS for Wireless IP Cameras  
*A cybersecurity solution for IoT surveillance devices*  

---

## 🏠 Home  
**Purpose**: Protect wireless IP cameras (e.g., Tapo, Ezviz) from botnets, DoS/DDoS, and unauthorized access using a resource-efficient Intrusion Detection System (IDS).  

---

## 📖 Table of Contents  
1. [Project Scope](#-project-scope)  
2. [Technical Design](#-technical-design)  
3. [Requirements](#-requirements)  
4. [Installation & Setup](#-installation--setup)  
5. [Testing & Results](#-testing--results)  
6. [FAQs](#-faqs)  

---

## 🔍 Project Scope  
A **lightweight Network Security solution** that:  
- Monitors traffic at strategic points in private networks.  
- Uses **Suricata NIDS** (Network-Based Intrusion Detection System).  
- Alerts users about suspicious activities in real-time.  

**Key Focus**:  
✔ Optimized for low-resource IoT devices  
✔ Custom rules for wireless IP cameras  

---

## 🛠️ Technical Design  

### **Network Topology**  
```plaintext
[Internet] → [Wi-Fi Router] → [Tapo Camera] → [Suricata IDS] → [Alerts/Logs]
```

### **Use Case Diagram**  
![Use Case Diagram](images/USECASE.jpg)  
*(Attach your diagram file in the Wiki)*  

---

## 📋 Requirements  

### **A. Functional Requirements**  
1. Real-time traffic monitoring  
2. Alert generation for:  
   - Unauthorized access attempts  
   - DoS/DDoS attacks  
   - Botnet activity (e.g., Mirai)  

### **B. Non-Functional Requirements**  
1. **Performance**: <5% CPU overhead on camera operations  
2. **Compatibility**: Windows GUI environment (user-friendly)  

---

## ⚙️ Installation & Setup  

### **Steps**  
1. **Install Suricata**:  
   ```powershell
   choco install suricata  # Windows (via Chocolatey)
   ```
2. **Configure Rules**:  
   - Edit `suricata.yaml` to include custom IoT rules.  
   - Example rule for Tapo cameras:  
     ```yaml
     alert tcp any any -> $HOME_NET 554 (msg:"RTSP Exploit Attempt"; sid:100001;)
     ```  
3. **Run Detection**:  
   ```powershell
   suricata -c suricata.yaml -i Wi-Fi
   ```

---

## 📊 Testing & Results  

### **Test Cases**  
| Attack Type         | Detection Rate | False Positives |  
|---------------------|----------------|-----------------|  
| Brute Force Login   | 98%            | 2%              |  
| SYN Flood (DoS)     | 95%            | 1%              |  

### **Performance Impact**  
- **Latency**: +3ms (baseline: 50ms)  
- **Memory Usage**: +30MB (acceptable for IoT)  

---

## ❓ FAQs  

### **Q: Can this work with non-Tapo cameras?**  
**A**: Yes! Configure Suricata rules for your camera’s protocols (e.g., RTSP/HTTP).  

### **Q: Does this work on Linux/macOS?**  
**A**: The project is optimized for **Windows GUI** for:  
- Better visibility (logs/alerts).  
- No terminal expertise needed.  
- *(Linux/macOS support planned in v2.0)*  

---

### 🖼️ **How to Add Your Files**  
1. Click **Edit** in the Wiki.  
2. Use the `Attach files` button (📎) to upload:  
   - Images (e.g., `USECASE.jpg` → `![Diagram](USECASE.jpg)`)  
   - Config snippets (e.g., `rules/iot.rules`).  
```

---

### 🎨 **Formatting Tips**  
- Use `##` for sections, `###` for subsections.  
- Highlight code with triple backticks (```).  
- Add hyperlinks: `[text](URL)`.  

Let me know if you'd like to embed specific files (e.g., PDF reports)! 📄