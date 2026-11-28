# Newtworking_Fundamentals

# Huawei OLT – ONU Configuration & Management

A practical command reference for Huawei MA5608T / MA5683T OLTs. This documentation covers ONU discovery, authentication, VLAN assignment, service-port management, ONU monitoring, optical power checking, and troubleshooting.

---

## Table of Contents

- [1. OLT Login](#1-olt-login)
- [2. Discover New ONU](#2-discover-new-onu)
- [3. Check Available VLAN](#3-check-available-vlan)
- [4. Confirm and Register ONU](#4-confirm-and-register-onu)
- [5. Assign VLAN to ONU](#5-assign-vlan-to-onu)
- [6. ONU View and Confirm](#6-onu-view-and-confirm)
- [7. Remove ONU Service Port](#7-remove-onu-service-port)
- [8. Delete ONU](#8-delete-onu)
- [9. Check ONU Version](#9-check-onu-version)
- [10. Add ONU Description](#10-add-onu-description)
- [11. Search ONU by Serial Number](#11-search-onu-by-serial-number)
- [12. Check ONU List](#12-check-onu-list)
- [13. Check ONU Optical Power (dBm)](#13-check-onu-optical-power-dbm)
- [14. Check All ONU Status](#14-check-all-onu-status)
- [15. Check Traffic Table](#15-check-traffic-table)

---

## 1. OLT Login

Connect to the Huawei OLT through Telnet using MikroTik.

```bash
Username: root
Password: admin123
```

After successful login, the CLI prompt will appear:

```bash
MA5683T>
```

Enter privileged mode:

```bash
enable
```

Enter configuration mode:

```bash
config
```

Expected prompt:

```bash
MA5683T(config)#
```

---

## 2. Discover New ONU

Display all automatically discovered ONUs:

```bash
display ont autofind all
```

This command displays newly detected ONUs.

**Important:** Note the serial number (SN) of the desired ONU.

---

## 3. Check Available VLAN

Before assigning a VLAN, check which VLAN is available for the ONU.

Use the appropriate VLAN management commands for your OLT configuration.

Example VLAN: `2682`

---

## 4. Confirm and Register ONU

Register the ONU using its serial number.

```bash
ont confirm "SERIAL_NUMBER" all mac-auth oam ont-lineprofile-id 20 ont-srvprofile-id 20
```

Example:

```bash
ont confirm 4857544301040B60 all mac-auth oam ont-lineprofile-id 20 ont-srvprofile-id 20
```

After successful registration, the OLT will assign an **ONT ID**.

**Important:** Note the assigned ONT ID. You will need it when assigning the service-port VLAN.

---

## 5. Assign VLAN to ONU

### GPON Configuration

Command format:

```bash
service-port vlan VLAN_ID gpon F/S/P ont ONT_ID eth 1-4 multi-service user-vlan untagged tag-transform default
```

Example:

```bash
service-port vlan 2682 gpon 0/1/6 ont 23 eth 1-4 multi-service user-vlan untagged tag-transform default
```

### EPON Configuration

Command format:

```bash
service-port vlan VLAN_ID epon F/S/P ont ONT_ID eth 1-4 multi-service user-vlan untagged tag-transform default
```

Example:

```bash
service-port vlan 1211 epon 0/0/7 ont 10 eth 1-4 multi-service user-vlan untagged tag-transform default
```

**VLAN Assignment Completed!**

---

## 6. ONU View and Confirm

Enter the GPON interface:

```bash
interface gpon 0/0
```

Display automatically discovered ONU:

```bash
display ont autofind 0
```

Confirm ONU:

```bash
ont confirm 6 all sn-auth omci ont-lineprofile-id 10 ont-srvprofile-id 10
```

---

## 7. Remove ONU Service Port

Check the service-port configuration:

```bash
display service-port port 0/1/12 ont 65
```

Remove a service-port using its actual service-port ID:

```bash
undo service-port SERVICE_PORT_ID
```

**Note:** The service-port ID is not necessarily the same as the ONT ID.

---

## 8. Delete ONU

Enter the GPON interface:

```bash
interface gpon 0/0
```

Display all ONU information:

```bash
display ont info 0 all
```

Delete ONU:

```bash
ont delete 0 12
```

Command format:

```bash
ont delete F/S/P ONT_ID
```

---

## 9. Check ONU Version

Enter the GPON interface:

```bash
interface gpon 0/0
```

Check ONU firmware/version:

```bash
display ont version 0 0
```

---

## 10. Add ONU Description

Enter the GPON interface:

```bash
interface gpon 0/0
```

Modify ONU description:

```bash
ont modify 0 0 desc CUSTOMER_NAME
```

Example:

```bash
ont modify 0 5 desc BAS_CUSTOMER_01
```

---

## 11. Search ONU by Serial Number

Search the current configuration using an ONU serial number:

```bash
display current-configuration | include 52544B4711111111
```

Replace the serial number with the desired ONU SN.

---

## 12. Check ONU List

Display all ONU information on a GPON port:

```bash
interface gpon 0/0
display ont info 0 all
```

Example Output:

```text
-----------------------------------------------------------------------------
F/S/P    ONT     SN                  Control    Run       Config
         ID                          flag       state     state
-----------------------------------------------------------------------------
0/0/0     0     444243471C376253     active     offline   initial
0/0/0     1     4654544840AAEB4F     active     online    normal
0/0/0     2     4654544840AAED4D     active     online    normal
0/0/0     3     4857544301040B60     active     online    normal
0/0/0     4     485754430105C790     active     online    normal

-----------------------------------------------------------------------------
F/S/P     ONT-ID    Description
-----------------------------------------------------------------------------
0/0/0       0       ONT_NO_DESCRIPTION
0/0/0       1       ONT_NO_DESCRIPTION
0/0/0       2       ONT_NO_DESCRIPTION
0/0/0       3       ONT_NO_DESCRIPTION
0/0/0       4       ONT_NO_DESCRIPTION
```

### ONU Status Explanation

| Status | Meaning |
|---|---|
| Online | ONU is connected and operational |
| Offline | ONU is not currently connected |
| Active | ONU registration is active |
| Normal | ONU configuration is normal |
| Match | ONU configuration matches the profile |

---

## 13. Check ONU Optical Power (dBm)

Enter the GPON interface:

```bash
interface gpon 0/0
```

Check optical power for all ONUs:

```bash
display ont optical-info 0 all
```

Example Output:

```text
----------------------------------------------------------------------------
ONT   Rx Power   Tx Power   OLT Rx ONT Power   Temperature   Distance
ID    (dBm)      (dBm)      (dBm)              (C)           (m)
----------------------------------------------------------------------------
1     -28.23     2.54       -30.97             35            771
2     -22.29     2.66       -26.20             47            926
3     -20.13     2.12       -26.03             46            746
4     -22.44     2.39       -30.00             46            857
5     -20.41     2.22       -25.53             48            697
6     -22.29     2.41       -26.99             48            599
```

### Optical Power Reference

| Optical Power | Condition |
|---|---|
| -8 to -20 dBm | Generally Good |
| -20 to -25 dBm | Acceptable |
| -25 to -27 dBm | Low – Monitor |
| Below -27 dBm | Critical – Check Fiber |

*Note: These are indicative GPON receive-power ranges, not universal acceptance limits. Check the ONU and OLT optical specifications.*

---

## 14. Check All ONU Status

Display ONU summary information:

```bash
interface gpon 0/0
display ont info summary 0
```

This command provides a summary of ONUs registered on the selected GPON port.

---

## 15. Check Traffic Table

Display IP traffic table configuration:

```bash
display traffic table ip index 3
```

Replace `3` with the required traffic table index.

---

# Important Notes

- Always verify the correct F/S/P (Frame/Slot/Port) before executing commands.
- Verify the ONU serial number before registration.
- Record the ONT ID after successful registration.
- Make sure the VLAN exists and is available before assigning it.
- Verify the service-port configuration after VLAN assignment.
- Check optical power if an ONU remains offline.
- Be careful when deleting an ONU or removing a service-port.
- Command syntax may vary depending on Huawei OLT model and firmware version.

---

## Documentation Information

**Platform:** Huawei MA5608T / MA5683T  
**Technology:** GPON / EPON  
**Purpose:** ONU Registration, VLAN Configuration & Network Monitoring  
**Maintained by:** BAS Network Support Team

---

*This documentation is intended for authorized network administrators and ISP technical support engineers.*
