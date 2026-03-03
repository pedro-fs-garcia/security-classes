
## Information Security
- **OWASP Top 10:** practical mitigation of Injection, Broken Auth, XSS, CSRF.
- **Auth & AuthZ:** JWT vs stateful session; OAuth2 / OIDC fundamentals.
- **Secure Hashing:** bcrypt / Argon2, salting and credential management.
- **TLS enforcement and secrets management:** protecting traffic and secrets.
- **Cryptography basics:** practical use of symmetric and asymmetric encryption.

### Recommended Study Resources

#### 🌐 **The Source of Truth:** **OWASP Top 10 (Official Website)**.
* *Action:* Beyond the list itself, the "Vulnerable vs Secure" code examples provide practical context.

#### 📖 **Secure by Design** (Dan Bergh Johnsson, Deogun, Sawano)
* *Focus:* This book teaches how to design code that doesn't allow logic flaws.

#### 🔐 **Authentication:** **Auth0 Blog** & **JWT.io**.
* *Focus:* The "Token Storage" articles cover JWT storage options (LocalStorage vs HttpOnly Cookie), which is essential for Frontend/Mobile security.


#### 📖 **API Security in Action** (Neil Madden).
* *Usage:* Chapters on Rate Limiting and API Authentication.


This curriculum is structured around **Security Invariants** and the technical progression of the **Berkeley CS 161 course**, integrating the rigor expected of a Critical Systems Architect.

---

## 🛡️ Security (Berkeley CS 161 Track)

Focus on defining **Technical Guarantees** and minimizing the **Trusted Computing Base (TCB)**.

[UC Berkeley Information Security Course (CS 161)](https://fa25.cs161.org/)

1. Fundamentals and Design (The Architect's Core)
    * **Security Mindset:** Adversarial thinking and identification of attack vectors before implementation.
    * **TCB (Trusted Computing Base):** Identification and radical minimization of components that, if they fail, compromise the entire system.
    * **Design Principles:** Application of *Fail-safe Defaults*, *Least Privilege* and *Separation of Responsibility*.

2. Software & Memory Safety (Deep Engineering)
    * **Low-Level Vulnerabilities:** Understanding of *Buffer Overflows*, memory corruption and *Stack/Heap* manipulation.
    * **OS Mitigations:** Auditing defenses such as ASLR, Stack Canaries and NX Bits to ensure secure execution.

3. Applied Cryptography (State Guarantees)
    * **Primitives and Modes:** Correct use of Ciphers (AES-GCM), Hashing (SHA-256/Argon2) and MACs to ensure Confidentiality and Integrity.
    * **Trust Establishment:** Deep understanding of TLS Handshakes, Public Key Infrastructure (PKI) and digital signatures.

4. Network & Web Security (Attack Surface)
    * **Defense in Depth:** Mitigation of network attacks (DNS Spoofing, TCP Hijacking) and application layer protection.
    * **Web Isolation:** Mastery of *Same-Origin Policy* (SOP) and defenses against Cross-Site attacks (XSS, CSRF, SQLi).

### 🌐 **The Primary Source: UC Berkeley CS 161 Textbook**

* **Focus:** The course PDF follows a logical progression, with each diagram serving as an architectural blueprint.
[PDF](https://drive.google.com/drive/folders/1l4Im75cSoONGbOJexXIlUA7VAaeJaMVB?hl=pt-br)

### Alternative
[MIT](https://css.csail.mit.edu/6.5660/2024/)

### 📖 **Designing Secure Software - A Guide for Developers (Loren Kohnfelder)**

[BOOK](https://drive.google.com/drive/folders/1l4Im75cSoONGbOJexXIlUA7VAaeJaMVB?hl=pt-br)

* **Usage:** Serves as a theoretical complement for access control and auditing fundamentals aligned with the Berkeley curriculum.

