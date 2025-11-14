# GitHub Setup Guide

## 📋 Step-by-Step Instructions

### 1. Initialize Git Repository

```bash
cd "K:\Facebook Auto Forget Request\final"
git init
```

### 2. Add Files to Repository

```bash
git add licenses.json
git add README.md
git add LICENSE_SYSTEM.md
git add requirements.txt
```

**Note:** Do NOT add the main Python files to public repository for security.

### 3. Create Initial Commit

```bash
git commit -m "Initial commit: License system and documentation"
```

### 4. Connect to GitHub

```bash
git branch -M main
git remote add origin https://github.com/tovfikur/fb-auto-recover.git
```

### 5. Push to GitHub

```bash
git push -u origin main
```

---

## 🔄 Updating Licenses

When you need to add a new license:

### Step 1: Generate License Key

```bash
python license_manager.py
# User provides Hardware ID
```

Or in Python:
```python
from license_manager import generate_new_license

hardware_id = "user_hardware_id_here"
license_key = generate_new_license(hardware_id)
print(f"License Key: {license_key}")
```

### Step 2: Edit licenses.json

Add new license entry:
```json
{
  "key": "XXXXX-XXXXX-XXXXX-XXXXX",
  "hardware_id": "user_hardware_id",
  "created": "2025-01-15T12:00:00",
  "activated": true,
  "note": "User Name - Computer Description"
}
```

### Step 3: Commit and Push

```bash
git add licenses.json
git commit -m "Add license for [User Name]"
git push
```

---

## ✅ Verify Setup

After pushing, verify the license system works:

1. **Check GitHub URL:**
   ```
   https://raw.githubusercontent.com/tovfikur/fb-auto-recover/main/licenses.json
   ```

2. **Test License Activation:**
   ```bash
   python facebook_auto_clean.py
   ```

3. **Enter Your License Key:**
   - Use the key: `B6414-70623-BEB7F-94C55`
   - Should activate successfully

---

## 🛡️ Security Best Practices

### DO:
✅ Keep licenses.json public (it's safe - hardware-locked)
✅ Update licenses.json via Git
✅ Use meaningful notes for each license
✅ Verify license keys before distribution

### DON'T:
❌ Add main Python application files to public repo
❌ Share your license key publicly
❌ Reuse license keys across computers
❌ Modify license algorithm without updating all clients

---

## 📊 Current Setup

**Repository:** https://github.com/tovfikur/fb-auto-recover
**Branch:** main
**License File:** licenses.json
**Validation URL:** https://raw.githubusercontent.com/tovfikur/fb-auto-recover/main/licenses.json

**Test License:**
- Hardware ID: `e5b5bf234603a7dcebff5b262f8dcfbe`
- License Key: `B6414-70623-BEB7F-94C55`

---

## 🔧 Troubleshooting

### "Failed to push"
```bash
# Pull first if remote has changes
git pull origin main --rebase
git push origin main
```

### "Authentication failed"
Use GitHub Personal Access Token:
1. GitHub Settings → Developer Settings → Personal Access Tokens
2. Generate new token with `repo` permissions
3. Use token as password when pushing

### "License validation failed"
- Check GitHub repository is public
- Verify licenses.json is in root directory
- Check internet connection
- Verify URL: https://raw.githubusercontent.com/tovfikur/fb-auto-recover/main/licenses.json

---

**Your license system is ready!** 🎉
