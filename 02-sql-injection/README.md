# 02. DVWA: SQL Injection (SQLi)

## Overview
SQL Injection occurs when untrusted user input is concatenated directly into a database query, allowing an attacker to alter the query's logic and extract unauthorized data.

## Exploitation (Low Security)
* **Vulnerable Code:**
  ```php
  $id = $_REQUEST[ 'id' ];
  $query = "SELECT first_name, last_name FROM users WHERE user_id = '$id';";
  ```
* **Root Cause:** Raw user input (`$id`) is inserted directly inside single quotes with no validation or parameterization.
* **Payload:** `' OR '1'='1`
* **What Happened:** The leading `'` closes the original string early, turning the query into:
  ```sql
  SELECT first_name, last_name FROM users WHERE user_id = '' OR '1'='1';
  ```
  Because `'1'='1'` is always `TRUE`, the database returns every user in the table instead of just one.

## Remediation (Impossible Security)
The Impossible level stacks **4 layers of defense**:

1. **Anti-CSRF Token (`checkToken`):**
   ```php
   checkToken( $_REQUEST[ 'user_token' ], $_SESSION[ 'session_token' ], 'index.php' );
   ```
   *Note:* This does **not** stop SQL Injection—it prevents **CSRF (Cross-Site Request Forgery)** by verifying a secret one-time session token to confirm the form was submitted from the real DVWA page.
2. **Strict Type Validation:** `is_numeric( $id )` and `intval( $id )` reject any input that is not a pure integer before touching the database.
3. **Prepared Statements (Core Fix):**
   ```php
   $data = $db->prepare( 'SELECT first_name, last_name FROM users WHERE user_id = (:id) LIMIT 1;' );
   $data->bindParam( ':id', $id, PDO::PARAM_INT );
   $data->execute();
   ```
   Separates SQL **code** (`prepare`) from user **data** (`bindParam`), forcing the database to treat payloads like `' OR '1'='1` as plain text rather than executable commands.
4. **Row Limit Safety Net:** `LIMIT 1` in SQL and `$data->rowCount() == 1` in PHP ensure only a single record can ever be returned.

## Deep Dive (To Be Added Later)
* `UNION SELECT` payload to extract usernames and MD5 password hashes.
* Medium and High security filter bypasses.
