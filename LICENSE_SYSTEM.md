# License System Documentation

## 🔐 Hardware-Based License System

This application uses a hardware-based license system that ties each license to a specific computer. Each computer needs its own unique license key.

---

## 📋 How It Works

### 1. **Hardware Fingerprinting**
- The system generates a unique Hardware ID based on:
  - MAC Address
  - Computer Name
  - Processor Information
  - Operating System
- This creates a unique fingerprint for each computer

### 2. **License Validation**
- License keys are validated against GitHub repository
- Licenses are tied to specific Hardware IDs
- One license = One computer only

### 3. **Online + Offline Mode**
- **First activation**: Requires internet to validate from GitHub
- **After activation**: Works offline (license cached locally)
- **Re-validation**: Periodically checks GitHub when online

---

## 🚀 Setup Instructions

### For Users (Getting Licensed)

**Step 1: Run the Application**
```bash
python facebook_auto_clean.py
```

**Step 2: Copy Hardware ID**
- On first run, a license dialog will appear
- Click "📋 Copy" to copy your Hardware ID
- Send this Hardware ID to the admin/developer

**Step 3: Receive License Key**
- Admin will generate a license key for your Hardware ID
- You'll receive a key in format: `XXXXX-XXXXX-XXXXX-XXXXX`

**Step 4: Activate License**
- Enter the license key in the dialog
- Click "✓ Activate License"
- Application will start after successful activation

---

### For Admins (Generating Licenses)

**Step 1: Get Hardware ID from User**
User will send you their Hardware ID (32-character hex string)

**Step 2: Generate License Key**
Run the license manager tool:
```bash
python license_manager.py
```

Or use Python:
```python
from license_manager import generate_new_license

hardware_id = "abc123def456..."  # User's Hardware ID
license_key = generate_new_license(hardware_id)
```

**Step 3: Add to GitHub**

1. Edit `licenses.json` in your GitHub repo
2. Add new license entry:
```json
{
  "key": "XXXXX-XXXXX-XXXXX-XXXXX",
  "hardware_id": "user_hardware_id_here",
  "created": "2025-01-15T12:00:00",
  "activated": true,
  "note": "User Name - Computer Description"
}
```

**Step 4: Commit to GitHub**
```bash
git add licenses.json
git commit -m "Add license for new user"
git push origin main
```

**Step 5: Send License Key to User**
Send the generated license key (XXXXX-XXXXX-XXXXX-XXXXX) to the user

---

## 📁 GitHub Repository Setup

### 1. Create Repository (Already Done)
- Repository: `https://github.com/tovfikur/fb-auto-recover`
- Branch: `main`

### 2. Upload licenses.json
```bash
cd "K:\Facebook Auto Forget Request\final"
git init
git add licenses.json
git commit -m "Initial licenses file"
git branch -M main
git remote add origin https://github.com/tovfikur/fb-auto-recover.git
git push -u origin main
```

### 3. Keep licenses.json Updated
Every time you add a new license:
```bash
git add licenses.json
git commit -m "Add license for user XYZ"
git push
```

---

## 🔧 License Management Commands

### Generate Your Own Hardware ID
```bash
python license_manager.py
```
Output:
```
Your Hardware ID: abc123def456789...
Generated License Key: XXXXX-XXXXX-XXXXX-XXXXX
```

### Test License Activation
```bash
python license_dialog.py
```

### Check Current License Status
```python
from license_manager import LicenseManager

manager = LicenseManager()
info = manager.get_license_info()
print(info)
```

---

## 📊 licenses.json Format

```json
{
  "licenses": [
    {
      "key": "A1B2C-D3E4F-G5H6I-J7K8L",
      "hardware_id": "1234567890abcdef1234567890abcdef",
      "created": "2025-01-15T10:30:00",
      "activated": true,
      "note": "John Doe - Main Workstation"
    },
    {
      "key": "M9N0O-P1Q2R-S3T4U-V5W6X",
      "hardware_id": "fedcba0987654321fedcba0987654321",
      "created": "2025-01-16T14:20:00",
      "activated": true,
      "note": "Jane Smith - Laptop"
    }
  ]
}
```

---

## 🛡️ Security Features

✅ **Hardware-locked** - License tied to specific computer
✅ **SHA-256 hashing** - Secure license key generation
✅ **GitHub-based** - Centralized license management
✅ **Offline capable** - Works without internet after activation
✅ **Transfer prevention** - Can't copy license between computers

---

## ❓ Troubleshooting

### "Invalid license key"
- Check if license key is correctly typed
- Ensure no extra spaces
- Verify license exists in GitHub licenses.json

### "License already activated on another computer"
- This license is tied to a different computer
- Request a new license for your current computer

### "Failed to fetch licenses from GitHub"
- Check internet connection
- Verify GitHub repository is public
- Check repository URL in license_manager.py

### License works but app won't start
- Check license.dat file exists
- Verify hardware hasn't changed significantly
- Try re-activating license

---

## 🔄 How to Transfer License

**Licenses cannot be transferred between computers.**

If you need to use the app on a new computer:
1. Get the new computer's Hardware ID
2. Request a new license key from admin
3. Admin generates new license for new Hardware ID
4. Activate on new computer

---

## 📞 Support

For license issues:
1. Get your Hardware ID from the license dialog
2. Contact: [Your support email/contact]
3. Provide: Hardware ID + Computer description

---

## 🎯 Quick Start Example

**User Side:**
```bash
# Run app
python facebook_auto_clean.py

# Copy Hardware ID from dialog
# Send to admin: "abc123..."

# Receive key: "A1B2C-D3E4F-G5H6I-J7K8L"
# Enter key in dialog
# Click Activate
# ✓ Start using app!
```

**Admin Side:**
```bash
# Generate license
python license_manager.py
# Enter hardware ID: abc123...
# Copy generated key: A1B2C-D3E4F-G5H6I-J7K8L

# Update GitHub
# Edit licenses.json
# Add new entry
git add licenses.json
git commit -m "Add license"
git push

# Send key to user
```

---

**Your license system is now active!** 🎉
