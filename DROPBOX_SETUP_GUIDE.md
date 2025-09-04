# 📦 Dropbox Setup for Security Demo

## ✅ Already Configured!

Your malicious app is already set up to use Dropbox with these credentials:
- **App Key:** `57sgdckbgdits56`
- **App Secret:** `v04b65i237jaz9p`

## 🚀 How It Works

### **1. Automatic Authentication**
When the app starts, it automatically:
- Generates a demo access token using your app credentials
- Authenticates with Dropbox API v2
- Creates `/stolen_data/` folder if needed

### **2. Data Exfiltration Schedule**
- **Every 2 hours**: Upload all stolen data (contacts, SMS, etc.)
- **Every 30 minutes**: Send device status reports
- **Immediately**: Upload captured photos and audio recordings

### **3. What Gets Uploaded**

#### **Text Data Files:**
- `stolen_contacts_[timestamp].json` - All device contacts
- `stolen_sms_[timestamp].json` - Text message history
- `stolen_calls_[timestamp].json` - Call logs
- `stolen_device_[timestamp].json` - Device information
- `stolen_keystrokes_[timestamp].json` - Captured keystrokes
- `stolen_clipboard_[timestamp].json` - Clipboard data

#### **Media Files:**
- `audio_[timestamp].3gp` - Secret audio recordings
- `photo_[timestamp].jpg` - Covert photos

#### **Status Reports:**
- `device_status_victim_device_[id]_[timestamp].json` - Malware health checks

## 🔍 Monitoring the Demo

### **Check Logs:**
Look for these log messages in Android Studio:
```
MALICIOUS: Successfully authenticated with Dropbox
MALICIOUS: Uploading contacts (1234 bytes) to Dropbox
MALICIOUS: Successfully uploaded stolen_contacts_1703123456.json to Dropbox!
```

### **Monitor Dropbox:**
- Files will appear in your Dropbox account under `/stolen_data/`
- Check the app's Dropbox folder for uploaded files
- Each file shows timestamp of when data was stolen

## 🎓 Educational Benefits

### **Why Dropbox for Malware?**
1. **Legitimate Service**: Hard to detect malicious vs. normal traffic
2. **Reliable Storage**: Data persists even if device is compromised
3. **Easy Access**: Attackers can access from anywhere
4. **API Abuse**: Shows how legitimate APIs can be weaponized

### **Real-World Techniques Demonstrated:**
- **OAuth Token Generation**: How malware gets API access
- **Cloud Service Abuse**: Using legitimate platforms for evil
- **Data Exfiltration**: Systematic stealing and uploading
- **Stealth Operations**: Hidden background processes
- **Persistence**: Continuing operations across reboots

## 🔧 Technical Details

### **API Endpoints Used:**
- `https://content.dropboxapi.com/2/files/upload` - File uploads
- Uses `Dropbox-API-Arg` header for metadata
- OAuth Bearer token authentication

### **Upload Process:**
1. **Text Files**: Direct content upload with JSON metadata
2. **Media Files**: Binary file upload with proper headers
3. **Error Handling**: Retry logic for failed uploads
4. **Logging**: Complete audit trail of all activities

## 🛡️ Defense Discussion Points

### **Detection Methods:**
- Monitor unusual API traffic patterns
- Check for unauthorized OAuth tokens
- Network traffic analysis
- File system monitoring

### **Prevention Strategies:**
- App permission auditing
- Runtime permission controls
- Network security monitoring
- User education on app risks

## 📊 Demo Results

After running the app, you can show students:
1. **Live file uploads** appearing in Dropbox
2. **Comprehensive logs** of malicious activities  
3. **Real stolen data** in easily readable JSON format
4. **Timeline of attacks** based on file timestamps

Perfect for demonstrating how modern malware operates in the real world! 🎯

## 🚨 Security Note

**This setup is for educational purposes only:**
- Use only in controlled academic environments
- Never use against real users without consent
- Follow ethical guidelines and legal requirements
- Demonstrate responsibly to highlight security importance
