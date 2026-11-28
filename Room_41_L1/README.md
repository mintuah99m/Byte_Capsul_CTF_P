# 🛡️ TryHackMe Writeup: [রুমের নাম লিখুন, যেমন: Hamlet]

* **Platform:** TryHackMe
* **Room Link:** [রুমের নাম](রুমের_লিংক_দিন)
* **Difficulty:** Easy / Medium / Hard
* **Author:** Md. Syful Haque

---

## 📋 রুমের সংক্ষিপ্ত বিবরণ (Overview)
এই রুমে মূলত কী ধরনের দুর্বলতা (Vulnerability) বা সিস্টেম নিয়ে কাজ করা হয়েছে এবং মূল লক্ষ্য কী ছিল, তা সংক্ষেপে ২-৩ লাইনে লিখুন।

---

## 🔍 ধাপ ১: রিকনেসান্স ও স্ক্যানিং (Reconnaissance & Scanning)
প্রথমে টার্গেট মেশিনের ওপেন পোর্ট এবং সার্ভিসগুলো খুঁজে বের করার জন্য `Nmap` স্ক্যান চালানো হয়:

```bash
nmap -sC -sV -oN nmap_scan.txt <TARGET_IP>
```

**স্ক্যানের ফলাফল:**
* **Port 22 (SSH):** OpenSSH ...
* **Port 80 (HTTP):** Apache httpd ...

![Nmap Scan Result](PoC/01_nmap_scan.png)

---

## 🚪 ধাপ ২: ইনিশিয়াল অ্যাক্সেস ও এক্সপ্লয়টেশন (Exploitation)
ওয়েবসাইট বা সার্ভিসটি বিশ্লেষণ (Enumeration) করে যে দুর্বলতাটি পাওয়া গেছে এবং যেভাবে সিস্টেমে প্রবেশ করা হয়েছে তার বর্ণনা দিন।

```bash
# ব্যবহৃত কমান্ড বা পে-লোড এখানে লিখুন
```

![Exploitation PoC](PoC/02_exploitation.png)

---

## 👑 ধাপ ৩: প্রিভিলেজ এসকেলেশন (Privilege Escalation)
সাধারণ ইউজার থেকে `root` বা `Administrator` অ্যাক্সেস পাওয়ার প্রক্রিয়াটি এখানে লিখুন (যেমন: SUID, Cronjob, বা Sudo পারমিশন চেক)।

```bash
sudo -l
```

![Privilege Escalation](PoC/03_privesc.png)

---

## 🚩 প্রাপ্ত ফ্ল্যাগসমূহ (Captured Flags)
* **User Flag:** `THM{...}` *(নিরাপত্তার স্বার্থে আংশিক ঢেকে রাখতে পারেন)*
* **Root Flag:** `THM{...}`

---

## 💡 মূল শিক্ষণীয় বিষয় (Key Takeaways)
* এই রুম থেকে নতুন কোন টুল বা টেকনিক শেখা গেল তা বুলেট পয়েন্টে লিখুন।

