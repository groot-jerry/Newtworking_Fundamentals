# Huawei MA5683T OLT – ONU Registration & VLAN Assignment

This guide explains how to discover a newly connected ONU, register it on a Huawei MA5683T OLT, and assign a customer VLAN using CLI commands through Telnet via MikroTik.

This documentation covers both **GPON and EPON** ONU registration and VLAN configuration.

## Requirements

- Huawei MA5683T OLT
- MikroTik router with Telnet connectivity to the OLT
- PON Serial Number of the desired ONU
- Required VLAN ID
- PON ID
- Appropriate OLT login credentials

---

## Step 1: Login to the OLT

Connect to the Huawei MA5683T OLT via Telnet through MikroTik.

Enter your OLT login credentials:

```text
Username: root
Password: <OLT_PASSWORD>
```

After successful login, the CLI will display:

```text
MA5683T>
```

**Security Note:** Never publish actual OLT passwords, management IP addresses, or other sensitive network credentials in a public GitHub repository.

## Step 2: Enter Configuration Mode and Discover the ONU

Execute the following commands one by one.

**1. Enter privileged mode**

```bash
enable
```

CLI prompt:

```text
MA5683T#
```

**2. Enter configuration mode**

```bash
config
```

CLI prompt:

```text
MA5683T(config)#
```

**3. Discover newly connected ONUs**

```bash
display ont autofind all
```

This command displays the list of newly detected ONUs connected to the OLT.

Find your desired ONU from the list and note its **PON Serial Number (SN)**.

You will need this serial number to register the ONU.

## Step 3: Register the ONU

The registration procedure depends on the ONU technology: EPON or GPON.

### Option A: EPON ONU Registration

**1. Enter EPON interface mode**

```bash
interface epon 0/0
```

CLI prompt:

```text
MA5683T(config-if-epon-0/0)#
```

**2. Register the ONU using its PON Serial Number**

```bash
ont confirm "PON_SERIAL_NUMBER" all mac-auth oam ont-lineprofile-id 20 ont-srvprofile-id 20
```

Replace `PON_SERIAL_NUMBER` with the actual PON Serial Number obtained from the ONU autofind list.

### Option B: GPON ONU Registration

**1. Enter GPON interface mode**

```bash
interface gpon 0/0
```

CLI prompt:

```text
MA5683T(config-if-gpon-0/0)#
```

**2. Register the ONU using its PON Serial Number**

```bash
ont confirm "PON_SERIAL_NUMBER" all sn-auth omci ont-lineprofile-id 10 ont-srvprofile-id 10
```

Replace `PON_SERIAL_NUMBER` with the actual PON Serial Number obtained from the ONU autofind list.

**3. Note the assigned ONT ID**

After successful registration, the OLT will assign an ONT ID to the newly registered ONU.

Note down the assigned **ONT ID**, as it will be required when configuring the VLAN.

**4. Exit interface configuration mode**

```bash
quit
```

You should now return to:

```text
MA5683T(config)#
```

## Step 4: Assign VLAN to the ONU

After registering the ONU, assign the required VLAN using the service-port command.

The command differs depending on whether you are configuring a GPON or EPON ONU.

### Option A: Assign VLAN to GPON ONU

```bash
service-port vlan VLAN_ID gpon Frame_ID/Slot_ID/PON_ID ont ONT_ID eth 1-4 multi-service user-vlan untagged tag-transform default
```

### Option B: Assign VLAN to EPON ONU

```bash
service-port vlan VLAN_ID epon Frame_ID/Slot_ID/PON_ID ont ONT_ID eth 1-4 multi-service user-vlan untagged tag-transform default
```

### Command Parameters

| Parameter | Description |
|---|---|
| `VLAN_ID` | Required customer/service VLAN ID |
| `0` | Frame ID |
| `0` | Slot ID |
| `PON_ID` | PON port ID |
| `ONT_ID` | ONT ID assigned during registration |
| `eth 1-4` | ONU Ethernet ports 1 to 4 |

### Understanding the PON Interface

The interface format is:

```text
FRAME_ID/SLOT_ID/PON_ID
```

For example:

```text
0/0/3
```

This represents:

- Frame ID: `0`
- Slot ID: `0`
- PON ID: `3`

**Important:** The last number represents the PON ID. Replace it with the actual PON port number where the ONU is connected.

### Example: GPON VLAN Assignment

Suppose:

- VLAN ID: `1740`
- Frame ID: `0`
- Slot ID: `0`
- PON ID: `3`
- ONT ID: `15`

The command will be:

```bash
service-port vlan 1740 gpon 0/0/3 ont 15 eth 1-4 multi-service user-vlan untagged tag-transform default
```

### Example: EPON VLAN Assignment

Suppose:

- VLAN ID: `1740`
- Frame ID: `0`
- Slot ID: `0`
- PON ID: `7`
- ONT ID: `15`

The command will be:

```bash
service-port vlan 1740 epon 0/0/7 ont 15 eth 1-4 multi-service user-vlan untagged tag-transform default
```

**Important:** Always use the correct Frame ID, Slot ID, PON ID, ONT ID, and VLAN ID according to your OLT configuration.

## Step 5: Verify the Configuration

After completing ONU registration and VLAN assignment, verify the configuration.

**1. Check ONU information**

```bash
display ont info PON_ID all
```

**2. Check service-port configuration**

```bash
display service-port all
```

Verify the following:

- ONU registration status
- Correct ONT ID
- Correct PON interface
- Correct VLAN ID
- Correct service-port configuration

*Note: Verification command syntax may vary depending on the OLT software version and configuration.*

---

## Complete Workflow

```text
          Login to Huawei OLT
                   |
                   v
          Enter Enable Mode
                   |
                   v
          Enter Config Mode
                   |
                   v
          Discover New ONU
                   |
                   v
       Collect PON Serial Number
                   |
                   v
          Select EPON or GPON
                   |
                   v
              Register ONU
                   |
                   v
          Note Assigned ONT ID
                   |
                   v
          Identify PON ID
                   |
                   v
           Assign Customer VLAN
                   |
                   v
         Verify ONU & VLAN
                   |
                   v
                DONE!
```

## Important Notes

1. Always select the correct EPON or GPON interface.
2. Collect the correct PON Serial Number from the ONU autofind list.
3. Note the ONT ID assigned after successful registration.
4. Identify the correct PON ID where the ONU is physically connected.
5. Verify the VLAN ID before creating the service-port.
6. Ensure the correct Frame ID, Slot ID, and PON ID are used.
7. Use the appropriate ONT line profile and service profile for your network.
8. Verify the ONU registration and service-port configuration after completing the operation.
9. Never expose actual network credentials in public documentation.

---

## Device Information

| Item | Details |
|---|---|
| Device | Huawei MA5683T |
| Access Method | Telnet via MikroTik |
| Configuration | CLI |
| Operation | ONU Registration & VLAN Assignment |
| Technologies | GPON / EPON |

**Purpose:** Practical ISP NOC documentation for Huawei MA5683T OLT ONU registration and customer VLAN configuration.
