# Detecting-Brute-Force-Attack
## 📌 Description
This project simulates a brute force attack on a Windows system and analyzes security logs.

## ⚙️ Tools Used
- Windows Event Viewer

## 🔍 Steps
1. Simulated failed login attempts
2. Opened Event Viewer
3. Filtered Event ID 4625
4. Analyzed logs

## 📊 Results
- Multiple failed login attempts detected
- Source IP identified
- Attack pattern observed

## 🚨 Detection Rule
If more than 5 failed login attempts occur within a short period → Possible brute force attack

## 📸 Screenshots
![WhatsApp Image 2026-03-30 at 9 16 28 AM](https://github.com/user-attachments/assets/daa7efb4-828f-41f9-995b-0dc41f0830fb)
![WhatsApp Image 2026-03-30 at 9 16 28 AM (1)](https://github.com/user-attachments/assets/e197b691-ab52-427d-830e-e658c1daf46a)
![WhatsApp Image 2026-03-30 at 9 16 28 AM (2)](https://github.com/user-attachments/assets/60834a84-1896-4cd3-8e57-7588c1222027)
![WhatsApp Image 2026-03-30 at 9 16 28 AM (4)](https://github.com/user-attachments/assets/b2d11d37-8e33-4d40-a069-71e6d2ae7aac)
## ✅ Conclusion
SOC analysts can detect brute force attacks using log analysis techniques.
