# Week 0: Securing Accounts

My lecture notes and key takeaways from Week 0 of Harvard's CS50 Cybersecurity course.

## 📌 Core Concepts I Learned
* **Authentication vs. Authorization:**
  * *Authentication* is proving who I am (like entering a password or scanning a fingerprint).
  * *Authorization* is what the system lets me access once I'm logged in.
* **Why Long Passwords Beat Complex Ones:**
  * Attackers use automated brute-force scripts and dictionary lists to guess common words and short passwords in seconds.
  * Using a long passphrase (4–5 random words strung together) has way higher **entropy** (randomness) and is much harder for a computer to crack than a short password with a few symbols.
* **Password Managers:**
  * Reusing the same password everywhere is dangerous because of **credential stuffing**—if one website gets breached, attackers try that same email and password on all my other accounts.
  * A password manager generates and stores strong, unique passwords for every site so I only need to remember one strong master password.
* **Multi-Factor Authentication (MFA / 2FA):**
  * Adds extra layers of security beyond just a password using three factors:
    1. *Something I know* (password or PIN)
    2. *Something I have* (authenticator app or hardware security key)
    3. *Something I am* (fingerprint or face scan)
  * Authenticator apps (which use **TOTP** codes that change every 30 seconds) are much safer than SMS text codes, which can be intercepted via SIM swapping.
* **Phishing & Social Engineering:**
  * Hackers don't always break into systems technically—often they just trick people into handing over their passwords using fake login pages or urgent emails.
  * Always double-check the exact URL in the browser before typing a password.
* **Passkeys:**
  * A newer, passwordless way to log in using public-key cryptography stored directly on my device, making phishing almost impossible because there is no password to steal.

---

## 🛠️ Quick Vocabulary Recap
* **Brute-Force Attack:** Trying every possible password combination until one works.
* **Dictionary Attack:** Trying common words, leaked passwords, and predictable variations (like `Password123!`).
* **Entropy:** How unpredictable and random a password is.
* **SIM Swapping:** Tricking a mobile carrier into transferring a victim's phone number to a hacker's SIM card to steal 2FA SMS codes.

---

## 💡 My Personal Takeaways & Action Plan
* I realized how risky it is to reuse passwords across different sites, even for small accounts.
* Moving away from SMS-based 2FA toward an authenticator app or passkeys makes a huge difference in keeping accounts locked down.
* Going forward, I'm going to prioritize length over weird symbol combinations when creating master passwords or passphrases.
