# 01. DVWA: Command Injection

## Overview
Command Injection occurs when an application passes unsanitized user input directly into a system shell. In DVWA, the ping utility appends user input directly to a Linux `ping` command.

## Exploitation

### Low Security
* **Root Cause:** User input (`$target`) is passed directly into `shell_exec()` with zero validation.
* **Payload:** `127.0.0.1; id`
* **Result:** Executed the `id` command after ping, returning `uid=118(_dvwa)`.

### Medium Security (Filter Bypass)
* **Defense Attempted:** Developer added a blocklist stripping `;` and `&&`.
* **Why It Failed:** Blocklists miss alternative Linux command separators such as the pipe (`|`).
* **Payload:** `127.0.0.1 | id`
* **Result:** Bypassed the filter and executed `id`.

### High Security & Deep Dive (In Progress)
* **High Bypass Payload:** *(To be tested)*
* **Blind Injection Test:** *(To be tested)*
* **Post-Exploitation Enumeration:** *(To be tested)*

## Remediation (Impossible Level)
Instead of a blocklist, the secure implementation uses an **allowlist**:
1. Splits the IP string by `.` into 4 octets using `explode()`.
2. Verifies every octet is strictly numeric using `is_numeric()`.
3. Rejects any input that does not match a valid 4-part IPv4 address before touching the shell.
