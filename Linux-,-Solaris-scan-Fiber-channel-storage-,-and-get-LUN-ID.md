 Linux does have tools for scanning Fibre Channel (FC) storage, but unlike Sun Solaris's luxadm, it relies on multiple utilities depending on the specific task. Here's a breakdown of some commonly used commands:

**1. lsfacts:**

* This command provides information about SCSI devices, including FC HBAs (Host Bus Adapters) connected to your system. It can be used to list basic details like HBA model, firmware version, and attached LUNs (Logical Unit Numbers).

```bash
lsfacts | grep hba
```

**2. sg_inq:**

* This command is part of the `sg3utils` package and allows you to directly query a specific SCSI device (LUN) for details. You'll need the device name (e.g., /dev/sgX) to use this command effectively.

```bash
sg_inq /dev/sg3
```

**3. fcscan:**

* This command (part of the `scsi-tools` package) is used to scan for FC HBAs and attached devices. It can be helpful for discovering newly connected storage devices.

```bash
fcscan
```

**4. fcinfo:**

* This command (also part of the `scsi-tools` package) provides detailed information about FC HBAs and LUNs. It can be used to gather in-depth information about your FC storage configuration.

```bash
fcinfo hba
fcinfo host
fcinfo port
fcinfo target
```

**5. lsscsi:**

* This command lists all SCSI devices connected to the system, including FC LUNs. It offers a basic overview of attached storage devices.

```bash
lsscsi
```

**Choosing the Right Tool:**

* For a quick overview of FC HBAs and attached LUNs, `lsfacts` or `fcscan` might be sufficient.
* For detailed information about specific HBAs, ports, targets, or LUNs, use `fcinfo` with the appropriate arguments.
* `sg_inq` provides low-level details about a specific SCSI device.

**In Conclusion:**

Linux offers a combination of tools like `lsfacts`, `sg_inq`, `fcscan`, `fcinfo`, and `lsscsi` to scan and manage FC storage. While it doesn't have a single unified command like Solaris's luxadm, these tools provide comprehensive functionality for discovering, querying, and monitoring your FC storage infrastructure on Linux systems.