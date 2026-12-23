# Security Implications of WPA2 Handshake Capture



## What Does Capturing a WPA2 Handshake Mean?

When a client connects to a WPA2-protected wireless network, a 4-way handshake occurs between the client and the access point.  

Capturing this handshake does **not** immediately grant access to the network.

However, it allows an attacker to perform **offline password guessing attacks** against the captured data.

This shifts the attack from:
- Online authentication attempts (rate-limited and detectable)

To:
- Offline password cracking (unlimited attempts, no network interaction required)



## Why Is This Significant?

The key risk is not the handshake itself; it is what can be done with it.

If the network uses:
- A weak password
- A common password
- A short passphrase

An attacker may be able to recover the pre-shared key using dictionary or brute-force attacks.

Because this process is performed offline:
- The router cannot detect it
- The victim receives no alerts
- No further interaction with the network is required



## Real-World Risk Level

The actual severity depends on the strength of the Wi-Fi password.

| Password Strength     | Risk Level |
| --- | --- |
| Weak / Common         | High       |
| 8–10 characters       | Moderate   |
| 12+ random characters | Low        |
| 16+ random characters | Very Low   |
 
A strong, randomly generated passphrase significantly reduces risk.



## Modern Protections

### 1. Strong Passphrases

Use:
- 12–16+ characters minimum
- Random combinations of letters, numbers, and symbols
- Avoid dictionary words or personal information

Example of strong format:

T9v$2qL!mX7rPz4K

Although this example would serve as a strong password, it has the obvious downside of inconveniencing
the user. This highlights the inversely proportional nature between security and convenience.

### 2. Enable WPA3

WPA3 replaces WPA2’s pre-shared key exchange with **SAE (Simultaneous Authentication of Equals)**.

Benefits:
- Resistant to offline dictionary attacks
- Each authentication attempt requires live interaction
- Improved cryptographic protections



### 3. Enable Protected Management Frames (802.11w / PMF)

PMF protects management frames such as:
- Deauthentication
- Disassociation

Without PMF, attackers can force reconnections to capture handshakes.

With PMF enabled:
- Spoofed deauthentication frames are rejected
- Forced handshake capture becomes significantly harder



### 4. Disable WPS

Wi-Fi Protected Setup (WPS) can introduce additional attack surfaces.

If not needed, disable it in router settings.



### 5. Use Updated Hardware & Firmware

Ensure:
- Router firmware is up to date
- WPA3 is supported if available
- Legacy security modes (WEP, WPA) are disabled



## Defensive Perspective

Capturing a handshake demonstrates:

- Why strong password hygiene matters
- Why WPA3 adoption is important
- Why PMF should be enabled when available

The vulnerability is not the protocol itself — it is weak credential practices combined with outdated configurations.



## Ethical Considerations

This analysis was conducted strictly within a controlled lab environment using personally owned hardware.

Unauthorized interception of wireless authentication traffic may be illegal depending on jurisdiction.

This project is intended for educational and defensive security awareness purposes only.
