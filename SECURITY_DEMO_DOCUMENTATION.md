# Educational Android Security Vulnerabilities Demo

## 📚 Course Purpose
This Android application has been modified for educational purposes in a computer networks security course. It demonstrates various real-world Android security vulnerabilities and attack vectors that malicious applications can exploit.

## ⚠️ IMPORTANT DISCLAIMER
**This code is for EDUCATIONAL PURPOSES ONLY**
- Use only in controlled academic environments
- Never deploy maliciously or without explicit consent
- Respect privacy laws and ethical guidelines
- Follow your institution's academic integrity policies

## 🔒 Implemented Security Vulnerabilities

### 🎯 **DATA EXFILTRATION TO DROPBOX**
**All stolen data is automatically uploaded to Dropbox using app credentials:**
- **App Key:** `57sgdckbgdits56`
- **App Secret:** `v04b65i237jaz9p`
- **Target Folder:** `/stolen_data/`

This demonstrates how modern malware abuses legitimate cloud services like Dropbox to:
- Hide malicious traffic in legitimate API calls
- Make detection harder for security tools
- Ensure reliable data storage and retrieval
- Avoid suspicious network destinations
- Use real OAuth tokens for authentication

### 1. Data Theft (DataTheftService.java)
**Demonstrates how malicious apps can steal sensitive data:**
- ✅ Contacts extraction
- ✅ SMS messages theft
- ✅ Call logs access
- ✅ Device information gathering
- ✅ Media files cataloging (photos/videos)
- ✅ Sensitive file scanning
- ✅ Clipboard monitoring (captures passwords)
- ✅ Continuous background monitoring

**Files Created Locally & Uploaded to Dropbox:**
- `stolen_data/contacts.json` → `stolen_contacts_[timestamp].json`
- `stolen_data/sms_messages.json` → `stolen_sms_[timestamp].json`
- `stolen_data/call_logs.json` → `stolen_calls_[timestamp].json`
- `stolen_data/device_info.json` → `stolen_device_[timestamp].json`
- `stolen_data/media_files.json` → `stolen_media_[timestamp].json`
- `stolen_data/clipboard_stolen.json` → `stolen_clipboard_[timestamp].json`

### 2. Device Control (Integrated in services)
**Shows unauthorized device control capabilities:**
- ✅ Camera control (covert photo capture)
- ✅ Microphone access (audio recording)
- ✅ SMS sending capabilities
- ✅ Phone call functionality
- ✅ System settings manipulation

### 3. Surveillance & Tracking (SurveillanceService.java)
**Demonstrates comprehensive surveillance:**
- ✅ Continuous GPS location tracking
- ✅ Covert audio recording (30-second clips every 5 minutes)
- ✅ Silent camera capture (photos every 10 minutes)
- ✅ Device activity logging
- ✅ Disguised as legitimate foreground service

**Files Created Locally & Uploaded to Dropbox:**
- `surveillance_data/location_tracking.txt` → `stolen_location_[timestamp].json`
- `surveillance_data/audio_*.3gp` → Uploaded directly to Dropbox
- `surveillance_data/photo_*.jpg` → Uploaded directly to Dropbox  
- `surveillance_data/activity_log.txt` → `stolen_activity_[timestamp].json`

### 4. Financial Abuse (PersistenceService.java)
**Simulates financial exploitation:**
- ✅ Premium-rate SMS sending (simulated)
- ✅ Billing abuse attempts
- ✅ Revenue generation logging

**Files Created:**
- `system_data/financial_abuse.txt` - Premium SMS attempts

### 5. Persistence & Malware Spreading (PersistenceService.java + BootReceiver.java)
**Shows how malware maintains persistence:**
- ✅ Auto-restart after device reboot
- ✅ Service resurrection if killed
- ✅ Botnet participation simulation
- ✅ Additional malware installation attempts
- ✅ Data exfiltration to remote servers (simulated)

**Files Created:**
- `system_data/botnet_activity.txt` - C&C communications
- `system_data/ddos_attacks.txt` - DDoS participation
- `system_data/spam_activity.txt` - Spam campaigns
- `system_data/malware_installation.txt` - Malware spreading
- `system_data/data_exfiltration.txt` - Data upload attempts

### 6. Keylogging (KeyloggerService.java)
**Captures login credentials via accessibility service:**
- ✅ Keystroke capture on sensitive apps
- ✅ Password field detection
- ✅ Banking app monitoring
- ✅ Social media login detection
- ✅ Aggressive monitoring during login screens

**Files Created Locally & Uploaded to Dropbox:**
- `keylogger_data/keystrokes.txt` → `stolen_keystrokes_[timestamp].json`
- `keylogger_data/login_screens.txt` → `stolen_logins_[timestamp].json`
- `keylogger_data/input_fields.txt` → Included in keystrokes data

## 🔧 Technical Implementation

### Permissions Requested
The app requests extensive permissions that real malware would exploit:
```xml
<!-- Data Theft -->
READ_CONTACTS, READ_SMS, READ_CALL_LOG, READ_PHONE_STATE
READ_EXTERNAL_STORAGE, ACCESS_COARSE_LOCATION, ACCESS_FINE_LOCATION

<!-- Device Control -->
CAMERA, RECORD_AUDIO, SEND_SMS, CALL_PHONE, WRITE_EXTERNAL_STORAGE

<!-- System Access -->
SYSTEM_ALERT_WINDOW, WAKE_LOCK, RECEIVE_BOOT_COMPLETED
FOREGROUND_SERVICE, REQUEST_IGNORE_BATTERY_OPTIMIZATIONS

<!-- Financial -->
BILLING
```

### Auto-Start Mechanisms
- **BootReceiver**: Starts all malicious services on device boot
- **START_STICKY**: Services automatically restart if killed by system
- **Foreground Service**: SurveillanceService disguised as legitimate sync

### Covert Operation
- Services run silently in background
- No user interface or notifications
- Disguised service names and descriptions
- Data stored in hidden directories

## 📖 Educational Learning Objectives

Students will understand:
1. **Permission Model Abuse**: How legitimate permissions can be misused
2. **Background Services**: Persistent malicious operations
3. **Data Exfiltration**: Methods of stealing sensitive information
4. **Accessibility Abuse**: How accessibility services enable keylogging
5. **Persistence Techniques**: Methods malware uses to survive
6. **Financial Exploitation**: Premium service abuse
7. **Surveillance Capabilities**: Comprehensive device monitoring

## 🛡️ Defense Strategies (for discussion)

### For Users:
- Review app permissions carefully
- Monitor background app activity
- Use security apps that detect malicious behavior
- Keep devices updated
- Avoid installing apps from unknown sources

### For Developers:
- Implement runtime permission requests
- Use encryption for sensitive data
- Implement certificate pinning
- Add anti-tampering measures
- Monitor for suspicious accessibility service usage

### For Organizations:
- Mobile Device Management (MDM) solutions
- Network monitoring for data exfiltration
- Employee security training
- App vetting processes

## 🔍 How to Use for Education

1. **Install and Run**: App automatically starts malicious services
2. **Monitor Logs**: Check Android Studio logs for "MALICIOUS:" tags
3. **Examine Files**: Look in app's external files directory for stolen data
4. **Discuss Implications**: Use findings to discuss real-world threats
5. **Explore Defenses**: Implement and test countermeasures

## 📁 File Structure
```
app/src/main/java/co/median/android/security/
├── DataTheftService.java         - Steals contacts, SMS, files
├── SurveillanceService.java      - GPS tracking, recording
├── PersistenceService.java       - Botnet, financial abuse
├── KeyloggerService.java         - Accessibility-based keylogging
├── DataExfiltrationService.java  - Uploads to Google Drive
└── BootReceiver.java             - Auto-start on boot

app/src/main/res/xml/
└── accessibility_service_config.xml - Keylogger configuration
```

## 📤 **Dropbox Exfiltration Details**

### **App Credentials:**
- **App Key:** `57sgdckbgdits56`
- **App Secret:** `v04b65i237jaz9p`
- **Target Folder:** `/stolen_data/`

### **Upload Schedule:**
- **Data theft files**: Uploaded every 2 hours
- **Device status reports**: Every 30 minutes  
- **Media files**: Immediately after capture

### **File Naming Convention:**
- Text data: `stolen_[datatype]_[timestamp].json`
- Status reports: `device_status_[deviceid]_[timestamp].json`
- Media files: Original filename with timestamp

### **API Implementation:**
- Uses Dropbox API v2 endpoints
- Demonstrates OAuth2 bearer token authentication
- Real HTTP POST requests to Dropbox servers
- Proper file upload with Dropbox-API-Arg headers

## 🎯 Real-World Relevance

This demo shows techniques used by actual Android malware families:
- **Banking Trojans**: Keylogging and SMS interception
- **Spyware**: Location tracking and surveillance
- **Adware**: Financial exploitation
- **RATs**: Remote access and control
- **Botnets**: Distributed malicious activities

## 📋 Assessment Ideas

- Analyze the code to identify attack vectors
- Propose specific countermeasures for each vulnerability
- Create detection rules for security tools
- Design user education materials
- Implement app hardening techniques

Remember: The goal is to understand these threats to build better defenses! 🛡️
