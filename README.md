# Secure Mail Server – Postfix & Dovecot

A two-VM Linux-based mail server project implementing SMTP, IMAP, POP3, email authentication, TLS encryption, spam filtering and secure email delivery.

## 1. Project Overview

This project demonstrates how to build a private mail server environment using two Linux virtual machines.

The architecture separates outgoing/incoming SMTP processing from mailbox storage and retrieval.

**Main objectives:**
- Configure Postfix as the SMTP mail server.
- Configure Dovecot for IMAP, POP3 and LMTP.
- Implement TLS encryption for secure communication.
- Configure SASL authentication and PAM.
- Implement spam and virus scanning.
- Configure SPF, DKIM and DMARC email authentication.
- Use Sieve rules to automatically filter spam emails.
- Configure private DNS using BIND.

## 2. Project Architecture

The project uses two virtual machines:

| VM | Operating System | Main Responsibility |
|---|---|---|
| VM 1 | AlmaLinux | Postfix, DNS, email authentication and security scanning |
| VM 2 | Kali Linux | Dovecot, IMAP, POP3, LMTP and Sieve |

**Mail delivery flow:**

```text
                 Email Client
                      |
                      | SMTP
                      v
              +---------------+
              |   Postfix     |
              |   AlmaLinux   |
              +---------------+
                      |
             SASL Authentication
                      |
              +---------------+
              |    Amavis     |
              | SpamAssassin  |
              |    ClamAV     |
              +---------------+
                      |
             Email Authentication
                SPF / DKIM / DMARC
                      |
                      | LMTP (Port 24)
                      v
              +---------------+
              |    Dovecot    |
              |    Kali VM    |
              +---------------+
                      |
                Sieve Filtering
                      |
                +-----------+
                |  Maildir  |
                +-----------+
                      |
             +--------+--------+
             |                 |
           IMAPS              POP3S
          Port 993           Port 995
             |                 |
             +--------+--------+
                      |
                 Email Client
```

## 3. Technology Stack

### SMTP and Mail Processing
- Postfix 3.8.5 – SMTP mail transfer agent.
- Cyrus SASL – SMTP authentication.
- PAM – Authentication integration.
- LMTP – Local Mail Transfer Protocol for mailbox delivery.

### Security and Email Authentication
- TLS – Encrypts mail server connections.
- SPF – Helps verify authorized sending servers.
- OpenDKIM 2.11.0 – Adds DKIM signatures.
- OpenDMARC 1.4.2 – DMARC policy evaluation.
- Amavis 2.13.1 – Connects mail processing with scanning services.

### Spam and Virus Filtering
- SpamAssassin 4.0.1 – Spam detection.
- ClamAV 1.4.6 – Antivirus scanning.

### DNS
- BIND 9.18.33 – DNS service.
- A, AAAA and MX records for mail server name resolution and routing.

### Mailbox and Retrieval
- Dovecot 2.4.5 – IMAP and POP3 server.
- Pigeonhole / Sieve 2.4.5 – Email filtering rules.
- Maildir – Mailbox storage format.

## 4. DNS Configuration

The private lab domain used in this project is:

`company.test`

Important DNS records:

| Record | Purpose |
|---|---|
| A | Maps hostname to IPv4 address |
| AAAA | Maps hostname to IPv6 address |
| MX | Identifies the mail server |
| TXT | Used for SPF, DKIM and DMARC records |

The DNS zone is configured in:

`/etc/named.conf`

Zone file:

`company.test.zone`

## 5. Postfix Configuration

Postfix runs on AlmaLinux and handles SMTP mail processing.

Important configuration files:

| File | Purpose |
|---|---|
| main.cf | Main Postfix configuration |
| master.cf | Postfix service configuration |
| transport | Custom mail routing rules |
| opendkim.conf | DKIM configuration |
| opendmarc.conf | DMARC configuration |
| amavisd.conf | Amavis configuration |
| local.cf | SpamAssassin configuration |
| scan.conf | ClamAV scanning configuration |

### LMTP Transport Configuration

The domain is routed to Dovecot using LMTP.

Example transport entry:

```text
company.test    lmtp:[192.168.1.11]:24
```

After modifying the transport map:

```bash
postmap lmdb:/etc/postfix/transport
systemctl reload postfix
```

## 6. Dovecot Configuration

Dovecot runs on Kali Linux and provides secure email retrieval and mailbox delivery.

Important services:

| Service | Port | Purpose |
|---|---:|---|
| LMTP | 24 | Mail delivery from Postfix |
| IMAPS | 993 | Secure IMAP access |
| POP3S | 995 | Secure POP3 access |

Important configuration files:

- `/etc/dovecot/dovecot.conf`
- `/etc/dovecot/conf.d/`
- `/home/bob/sieve/spam.sieve`

### Mailbox Structure

Mail is stored using the Maildir format.

```text
/home/bob/Maildir/
├── cur/
├── new/
├── tmp/
└── .Spam/
    ├── cur/
    ├── new/
    └── tmp/
```

## 7. Sieve Spam Filtering

Pigeonhole Sieve is used to automatically move spam messages into the Spam mailbox.

Example rule:

```sieve
require ["fileinto"];

if header :is "X-Spam-Flag" "YES" {
    fileinto "Spam";
    stop;
}
```

The rule checks the spam header added during server-side scanning and moves matching messages into the Spam mailbox.

## 8. TLS Certificate Configuration

A private Certificate Authority (CA) was created for the lab.

The Dovecot server certificate was issued for:

`imap.company.test`

The CA certificate was installed into AlmaLinux's trusted certificate store.

Certificate verification was tested using OpenSSL with hostname validation.

Successful verification returned:

```text
Verification: OK
Verify return code: 0 (ok)
```

TLS was tested for both IMAPS and POP3S without disabling certificate verification.

**Security note:** Private CA and server private keys must never be committed to this repository.

## 9. Testing and Verification

The following tests were performed:

### SMTP and LMTP Delivery
- Sent test emails using the local mail system.
- Verified Postfix delivery to Dovecot through LMTP.
- Checked the transport map.

### Spam Detection
- Used the GTUBE test string to test SpamAssassin.
- Verified spam headers such as `X-Spam-Flag: YES`.
- Verified spam messages were delivered to the Spam mailbox.

### Header Spoofing Test
- Sent a normal email containing a forged `X-Spam-Flag: YES` header.
- Verified that Amavis removed the forged header and inserted its own scan result.
- Confirmed the normal message remained in Inbox.

### IMAPS and POP3S
- Tested secure mailbox access using OpenSSL and curl.
- Verified certificate trust and hostname matching.
- Confirmed successful email retrieval.

## 10. Problems Faced and Solutions

| Problem | Solution |
|---|---|
| Postfix delivery to Dovecot was not working | Configured LMTP transport mapping and verified the transport map |
| Spam messages were not moving automatically | Configured Sieve rules and enabled the Sieve plugin for LMTP |
| Forged spam headers could affect filtering | Enabled Amavis removal of existing spam headers |
| Dovecot certificate was not trusted | Created a private CA and installed its public certificate into AlmaLinux's trust store |
| Certificate hostname verification failed | Issued the Dovecot certificate for `imap.company.test` and tested hostname validation |
| Interactive OpenSSL POP3 retrieval encountered a renegotiation error | Verified POP3S retrieval using curl without weakening TLS settings |

## 11. Repository Structure

```text
Secure_Mail/
│
├── certificates/
│   ├── company-ca.crt
│   └── dovecot-server.crt
│
├── dns/
│   ├── named.conf
│   └── company.test.zone
│
├── dovecot/
│   ├── conf.d/
│   ├── dovecot.conf
│   ├── alice-spam.sieve
│   └── bob-spam.sieve
│
├── postfix/
│   ├── main.cf
│   ├── master.cf
│   ├── transport
│   ├── opendkim.conf
│   ├── opendmarc.conf
│   ├── amavisd.conf
│   ├── local.cf
│   └── scan.conf
│
├── .gitignore
└── README.md
```

## 12. Security Considerations

- Never upload private TLS or CA keys.
- Never commit passwords or authentication credentials.
- Review configuration files before publishing.
- Keep private mailbox data outside the repository.
- Use trusted certificates and secure TLS settings.
- Use this private lab domain for testing, not as a publicly routable production mail domain.

## 13. Learning Outcomes

Through this project, we gained practical experience with:

- Linux server administration.
- SMTP, IMAP, POP3 and LMTP.
- Postfix and Dovecot configuration.
- DNS and email authentication.
- TLS certificates and certificate authorities.
- Spam and antivirus scanning.
- Sieve-based email filtering.
- Troubleshooting and log analysis.
- Secure communication between Linux virtual machines.

---

**Project:** Secure Mail Server Using Postfix and Dovecot  
**Environment:** AlmaLinux + Kali Linux Virtual Machines  
**Domain:** company.test  
**Purpose:** Cybersecurity learning and practical mail server administration.

## 14. Project Demonstration

The following screenshots demonstrate successful configuration and testing of the Secure Mail Server.

### 1. Postfix to Dovecot Mail Delivery

Successful email delivery from Postfix to Dovecot using LMTP.

![LMTP Mail Delivery](./screnshots/01-lmtp-delivery.png)

### 2. Spam Detection using SpamAssassin

GTUBE test email detected as spam, with spam headers added during scanning.

![Spam Detection](./screnshots/02-spam-detection.png)

### 3. Automatic Spam Filtering using Sieve

Dovecot Sieve automatically moves detected spam messages into Bob's Spam mailbox.

![Sieve Spam Filtering](./screnshots/03-sieve-filtering.png)

### 4. TLS Certificate Verification

Successful certificate-chain and hostname verification for the Dovecot IMAPS service.

![TLS Certificate Verification](./screnshots/04-tls-verification.png)

### 5. Secure Email Retrieval

Successful secure email retrieval using IMAPS and POP3S.

![Secure Email Retrieval](./screnshots/05-secure-mail-retrieval.png)
