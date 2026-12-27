# Huawei MA5683T OLT – ONU Registration, VLAN Assignment & Removal

A practical ISP NOC documentation guide for Huawei MA5683T OLT covering ONU discovery, GPON/EPON registration, VLAN assignment, service-port management, verification, and ONU deletion using CLI.

## Table of Contents

- [Requirements](#-requirements)
- [1. Login to OLT](#1-login-to-olt)
- [2. Discover New ONU](#2-discover-new-onu)
- [3. ONU Registration](#3-onu-registration)
  - [GPON Registration](#option-a-gpon-onu-registration)
  - [EPON Registration](#option-b-epon-onu-registration)
- [4. VLAN Assignment](#4-vlan-assignment)
- [5. Verify Configuration](#5-verify-configuration)
- [6. ONU Removal & Deletion](#6-onu-removal--deletion)
- [7. Troubleshooting](#7-troubleshooting)
- [8. Quick Command Reference](#8-quick-command-reference)

## 📋 Requirements

- Huawei MA5683T OLT
- MikroTik router with Telnet connectivity to OLT
- Authorized OLT login credentials
- ONU Serial Number (SN)
- Required VLAN ID
- PON ID
- ONT Line Profile and Service Profile IDs

## 1. Login to OLT

Connect to the Huawei OLT through MikroTik using an authorized management connection.

Enter configuration mode:

```bash
enable
```
```bash
config
```

## 2. Discover New ONU

Find newly connected ONUs:

```bash
display ont autofind all
```

Collect the following information:

- ONU Serial Number (SN)
- Frame/Slot/PON (F/S/P)
- ONU Vendor
- ONU Model

## 3. ONU Registration

Registration depends on the ONU technology.

### Option A: GPON ONU Registration

Enter GPON interface mode:

interface gpon Frame_ID/Slot_ID

Example:
```bash
interface gpon 0/1
```

Register the ONU:

ont confirm PON_ID sn-auth omci ont-lineprofile-id 10 ont-srvprofile-id 10

Example:
```bash
ont confirm 3 sn-auth omci ont-lineprofile-id 10 ont-srvprofile-id 10
```

Replace the example SN and profile IDs with your actual values and confirm the command syntax supported by your OLT software.

### Option B: EPON ONU Registration

Enter EPON interface mode:

interface epon Frame_ID/Slot_ID

Example:
```bash
interface epon 0/0
```

Register the ONU:

ont confirm "PON_SERIAL_NUMBER" all mac-auth oam ont-lineprofile-id 20 ont-srvprofile-id 20

Example:
```bash
ont confirm 3 all mac-auth oam ont-lineprofile-id 20 ont-srvprofile-id 20
```
**Note:** Record the ONT ID assigned after successful registration.

## 4. VLAN Assignment

### GPON VLAN Assignment

General command:

service-port vlan VLAN_ID gpon FRAME_ID/SLOT_ID/PON_ID ont ONT_ID eth 1-4 multi-service user-vlan untagged tag-transform default

Example:
```bash
service-port vlan 1740 gpon 0/1/3 ont 2 eth 1-4 multi-service user-vlan untagged tag-transform default
```

### EPON VLAN Assignment

General command:

service-port vlan VLAN_ID epon FRAME_ID/SLOT_ID/PON_ID ont ONT_ID eth 1-4 multi-service user-vlan untagged tag-transform default

Example:
```bash
service-port vlan 1740 epon 0/0/7 ont 15 eth 1-4 multi-service user-vlan untagged tag-transform default
```

**Important:** VLAN handling, Ethernet port range, and tag transformation must match your network configuration.

## 5. Verify Configuration

Check registered ONUs:

display ont info PON_ID all

Example:
```bash
display ont info 3 all
```

Check a specific ONU:

display ont info PON_ID ONT_ID

Example:
```bash
display ont info 3 2
```

Check ONU Service-Port:

display service-port port Frame_ID/Slot_ID/PON_ID ont ONT_ID

Example:
```bash
display service-port port 0/1/3 ont 2
```

Check all Service-Ports:

```bash
display service-port all
```

## 6. ONU Removal & Deletion

Before deleting an ONU, remove its associated Service-Port configuration.

### Step 1: Identify ONU Service-Port

display service-port port Frame_ID/Slot_ID/PON_ID ont ONT_ID

Example:
```bash
display service-port port 0/1/3 ont 69
```

Example:

| Parameter | Value |
|---|---|
| Frame/Slot/PON | 0/1/3 |
| ONT ID | 69 |
| Service-Port Index | 857 |
| VLAN ID | 2445 |
| Status | Up |

### Step 2: Remove Service-Port

undo service-port PORT_ID

Example:
```bash
undo service-port 857
```

Use the actual Service-Port index returned by your OLT.

### Step 3: Verify Service-Port Removal

display service-port port Frame_ID/Slot_ID/PON_ID ont ONT_ID

```bash
display service-port port 0/1/3 ont 69
```

### Step 4: Delete ONU Registration

Enter GPON interface mode:

interface gpon Frame_ID/Slot_ID

Example:
```bash
interface gpon 0/1
```

Check registered ONUs:

display ont info PON_ID all

Exmaple:
```bash
display ont info 3 all
```

Delete the target ONU:

ont delete PON_ID ONT_ID

Example:
```bash
ont delete 3 69
```

### Step 5: Verify ONU Deletion

display ont info PON_ID all

Example:
```bash
display ont info 3 all
```

**Important:** Remove all relevant service-port entries associated with the target ONU before deleting it. Confirm the subscriber and ONU identity before proceeding.

## 7. Troubleshooting

### Error: End-to-end service flow exists

Example:

```text
Failure: This operation cannot be performed because the end-to-end service flow exists.
```

**Solution:**

First, identify the associated Service-Port:

```bash
display service-port port 0/1/3 ont 69
```

Remove the relevant Service-Port:

```bash
undo service-port 857
```

Then retry ONU deletion:

```bash
interface gpon 0/1
ont delete 3 69
```

### Other common checks

- Verify the correct F/S/P.
- Verify the ONU ID.
- Check the ONU registration status.
- Verify the VLAN ID.
- Check the Service-Port mapping.
- Confirm the ONU technology (GPON/EPON).

## 8. Quick Command Reference

| Operation | Command |
|---|---|
| Discover ONU | `display ont autofind all` |
| Enter GPON interface | `interface gpon 0/1` |
| Check ONU list | `display ont info 3 all` |
| Check specific ONU | `display ont info 3 69` |
| Check Service-Port | `display service-port port 0/1/3 ont 69` |
| Check all Service-Ports | `display service-port all` |
| Remove Service-Port | `undo service-port 857` |
| Delete ONU | `ont delete 3 69` |

---

## Device Information

| Item | Details |
|---|---|
| Device | Huawei MA5683T |
| Access Method | CLI / Telnet via MikroTik |
| Configuration | ONU Registration & VLAN Assignment |
| Technologies | GPON / EPON |
| Documentation | ISP NOC Technical Notes |

## Security Notes

- Never publish OLT passwords or management IP addresses.
- Use authorized OLT accounts.
- Verify the subscriber before deleting an ONU.
- Prefer secure management access over unencrypted Telnet where supported.
- Always verify configuration changes after execution.

---

**Author:** Engr. Junaed Hossain Jibon (Network Engineer_NOC at BAS Network)


**Purpose:** Practical ISP NOC Engineering Documentation.

**Disclaimer:** Commands are examples. Syntax and supported features may vary depending on Huawei OLT software version and configuration.
