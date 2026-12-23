# Day 04 – Basic Device Security | CCNA Lab

## Overview

This Cisco Packet Tracer lab demonstrates how to secure a router and switch using Cisco IOS CLI commands, configure device hostnames, protect privileged EXEC mode, and save device configurations.

## Network Topology

```text
                         PC1
                         |
R1 (2911) ---------- SW1 (2960-24TT) ----- PC2
                         |
                         PC3
```

| Device | Model | Hostname |
|---|---|---|
| Router | Cisco 2911 | R1 |
| Switch | Cisco 2960-24TT | SW1 |
| End devices | PC-PT | PC1, PC2, PC3 |

No IP address configuration is required for this lab.

## Lab Objectives

- Configure device hostnames.
- Protect privileged EXEC mode with a password.
- Compare plaintext passwords, Type 7 encryption, and Type 5 hashing.
- Verify running configurations.
- Save configuration changes to NVRAM.

## CLI Modes

| Mode | Prompt | Purpose |
|---|---|---|
| User EXEC | `R1>` | Limited device access |
| Privileged EXEC | `R1#` | Administrative access |
| Global configuration | `R1(config)#` | Modify device settings |

## Lab Configuration

Open each device in Packet Tracer and select the **CLI** tab. Perform the following steps on R1, then repeat them on SW1 using the appropriate hostname.

### 1. Configure hostnames

**Router:**

```text
Router> enable
Router# configure terminal
Router(config)# hostname R1
```

**Switch:**

```text
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1
```

### 2. Configure an unencrypted enable password

```text
R1(config)# enable password CCNA
```

This sets the password required to enter privileged EXEC mode.

### 3. Test the enable password

```text
R1(config)# end
R1# disable
R1> enable
Password:
R1#
```

Enter `CCNA` at the password prompt. Characters are not displayed while typing.

### 4. View the current password

```text
R1# show running-config
```

Expected configuration entry:

```text
enable password CCNA
```

The password is stored in plaintext.

### 5. Enable password encryption

```text
R1# configure terminal
R1(config)# service password-encryption
R1(config)# end
```

This obfuscates existing and future supported plaintext passwords using Type 7 encryption.

### 6. Verify password encryption

```text
R1# show running-config
```

Expected configuration format:

```text
enable password 7 [encoded-password]
```

The actual encoded value may differ.

### 7. Configure a stronger enable secret

```text
R1# configure terminal
R1(config)# enable secret Cisco
R1(config)# end
```

The enable secret is stored as a password hash and takes precedence over the enable password.

### 8. Test the enable secret

```text
R1# disable
R1> enable
Password:
R1#
```

Enter `Cisco`, not `CCNA`.

### 9. Verify both password types

```text
R1# show running-config
```

Expected configuration format for this lab:

```text
enable secret 5 [MD5-hash]
enable password 7 [encoded-password]
```

| Type | Description | Security |
|---|---|---|
| 0 | Plaintext | Unprotected |
| 7 | Reversible obfuscation | Weak |
| 5 | MD5-based password hash | Legacy; stronger than Type 7 |

Type 5 is expected in the older Packet Tracer IOS used by the lab. Modern Cisco IOS versions may use stronger password hashing types. The example passwords are for practice only.

### 10. Save device configuration

```text
R1# copy running-config startup-config
Destination filename [startup-config]?
```

Press **Enter** to accept the default filename.

Repeat the configuration and verification on SW1, including saving its configuration.

## Verification Checklist

- [ ] Router hostname is R1.
- [ ] Switch hostname is SW1.
- [ ] Initial enable password is CCNA.
- [ ] Supported plaintext passwords are obfuscated after enabling password encryption.
- [ ] Enable secret is Cisco and takes precedence when entering privileged EXEC mode.
- [ ] Password types are verified in the running configuration.
- [ ] Both device configurations are saved.

## Key Commands

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` | Enter global configuration mode |
| `hostname R1` | Set device hostname |
| `enable password CCNA` | Configure an enable password |
| `service password-encryption` | Obfuscate supported plaintext passwords |
| `enable secret Cisco` | Configure a hashed enable secret |
| `show running-config` | Display current configuration |
| `disable` | Return to user EXEC mode |
| `end` | Return to privileged EXEC mode |
| `copy running-config startup-config` | Save current configuration |
| `show startup-config` | Verify saved configuration |

## Key Learnings

- Cisco IOS provides different privilege levels for device administration.
- The enable secret overrides the enable password when both are configured.
- Type 7 is reversible and does not provide strong password protection.
- Running configuration is held in RAM; startup configuration is saved in NVRAM.
- Configuration changes must be saved to survive a restart.

## References

- [Jeremy's IT Lab – Day 4: Basic Device Security](https://www.youtube.com/watch?v=SDocmq1c05s)
- [Cisco – Understand Cisco IOS Password Encryption](https://www.cisco.com/c/en/us/support/docs/security-vpn/remote-authentication-dial-user-service-radius/107614-64.html)
