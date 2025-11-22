# WordPress Username Enumeration Vulnerability

## 📌 Summary
During a legal security assessment on an in-scope WordPress website, I identified a **username enumeration vulnerability** where valid WordPress usernames are leaked via the login error messages and page source code. This increases the risk of password brute-force and targeted attacks.

---

## 🔍 Steps to Reproduce

### **1. Source Code Review**
While reviewing the HTML source code of a publicly accessible WordPress page, I found a username exposed in clear text: **drlcadmin**
This indicates that the username may belong to an admin or privileged user.

### **2. Verification via WordPress Login Page**
To confirm whether the username actually exists:

- I entered the username `drlcadmin` on the WordPress login page.
- Without trying to guess the password, I simply tested how the application responded.

**Observed response:**
> **“The password you entered for drlcadmin is incorrect.”**

This indicates the username is **valid**.

### **Control Test (Invalid Username)**
I tested a random username like: **randomtest123**
**Observed response:**
> **“Unknown username. Check again or try your email address.”**

This difference confirms username enumeration.

WordPress reveals whether a username exists based on differences in error messages:

| Username Type      | WordPress Response                              |
|--------------------|--------------------------------------------------|
| Valid Username     | “The password you entered for *username* is incorrect.” |
| Invalid Username   | “Unknown username.”                               |

Attackers can automate this behavior to enumerate all usernames using tools like:
- Burp Suite Intruder  
- WPScan  
- Hydra  
- Custom scripts  

---

## 🎯 Impact

- Valid usernames can be harvested.
- Admin username exposure increases risk.
- Enables brute-force attacks.
- Enables credential stuffing attacks.
- Helps attackers target specific users.

**Severity: Medium** (increases significantly if no MFA is enabled)

## 🛠️ Recommendations

1. **Use a generic login error message**, such as:
   > “Invalid username or password.”

2. **Enable rate limiting / CAPTCHA** on login pages.

3. **Hide usernames**:
   - Disable author archives.
   - Limit REST API exposure.
   - Remove username leaks from theme templates.

4. **Enable MFA** for all admin accounts.

5. Ensure strong, unique passwords are enforced.

---


## ⚠️ Legal Disclaimer
This finding was discovered during **authorized** testing on an in-scope target.  
No brute-force attempts or unauthorized access actions were performed.  
This repository is for educational and portfolio purposes only.

---

## ✨ Author
**Meeninti Anusha**  
Application Security & VAPT 







