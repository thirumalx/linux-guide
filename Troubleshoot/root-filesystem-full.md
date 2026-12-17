# Root Filesystem 100% Usage -- Incident Investigation and Resolution

## 1. Incident summary

The root filesystem (`/`) in the server reached 100%
utilization, while directory-level usage reported by `du` was
substantially lower.

The investigation identified a deleted `nohup.out` file that was still
held open by a running Java process:

  ------------------------------------------------------------------------
  Item                                Finding
  ----------------------------------- ------------------------------------
  Application                         `example.jar`

  Deleted file                        `/home/example/nohup.out`

  File descriptors                    `1` (stdout), `2` (stderr)

  Size before cleanup                 `63,437,276,244` bytes
                                      (approximately 59.1 GiB)
  ------------------------------------------------------------------------

**Resolution:** After confirming that the old log contents were no
longer required, the open file descriptor was truncated. Disk space was
reclaimed without restarting the Java application.

## 2. Initial symptoms

Root filesystem usage:

``` bash
df -hT /
```

``` text
Filesystem              Type  Size  Used Avail Use% Mounted on
/dev/mapper/OSVG-rootlv xfs   100G  100G  275M 100% /
```

Inode usage was not exhausted:

``` bash
df -i /
```

``` text
Filesystem               Inodes  IUsed  IFree IUse% Mounted on
/dev/mapper/OSVG-rootlv 1429232 861485 567747   61% /
```

Directory usage was substantially lower:

``` bash
sudo du -xhd1 / 2>/dev/null | sort -h
```

The reported total was approximately 40 GB, leaving a large discrepancy
compared with the 100 GB reported by `df`.

`df` reports filesystem block allocation, while `du` measures files
reachable through the directory tree. Deleted files that remain open by
a process can consume space while being absent from normal directory
listings and `du` results.

## 3. Investigation

### 3.1 Check for deleted files held open by processes

`lsof` was not installed, so the `/proc` filesystem was used:

``` bash
sudo find /proc/[0-9]*/fd -type l -lname '*deleted*' \
  -printf '%p -> %l\n' 2>/dev/null
```

Relevant output:

``` text
/proc/2789822/fd/1 -> /home/example/nohup.out (deleted)
```

### 3.2 Check the sizes of the deleted files

``` bash
sudo stat -Lc '%n : %s bytes (%b blocks)' \
  /proc/2789822/fd/1 \
  /proc/3416616/fd/1
```

Observed output:

``` text
/proc/2789822/fd/1 : 63437276244 bytes (123901080 blocks)
/proc/3416616/fd/1 : 171739 bytes (384 blocks)
```

The first file occupied approximately 59.1 GiB and was the primary cause
of the discrepancy.

### 3.3 Identify the process

``` bash
ps -fp 2789822
```

Observed output:

``` text
UID       PID     PPID  C STIME TTY  TIME       CMD
thirumal  2789822 1     37 Dec16 ?    10:40:50   java -jar example.jar
```

Additional process details:

``` bash
ps -o pid,ppid,user,stat,etime,cmd -p 2789822
```

The process was still running under the `thirumal` user. Its standard
output and standard error referred to the same deleted log file.

## 4. Resolution

### 4.1 Preconditions

Before truncating an open log file:

1.  Identify the process and confirm which application owns it.
2.  Confirm that the file is a disposable application output log.
3.  Confirm that the existing contents are no longer required for
    troubleshooting, audit, or investigation.
4.  Confirm that the file descriptor points to the intended deleted
    file.

Truncation permanently discards the existing contents.

### 4.2 Truncate the open file descriptor

The following command was used:

``` bash
sudo truncate -s 0 /proc/2789822/fd/1
```

Descriptors `1` and `2` referred to the same underlying file, so
truncating descriptor `1` was sufficient.

This reclaimed disk space without restarting the Java application.

### 4.3 Verification

Check filesystem usage:

``` bash
df -h /
```

Check the open descriptor:

``` bash
sudo stat -Lc '%s bytes' /proc/2789822/fd/1
```

Check that the application remains running:

``` bash
ps -fp 2789822
```

The disk space was successfully reclaimed, and the application did not
need to be restarted.

## 5. Root cause

The `example.jar` process continued writing to `nohup.out`
after the file had been deleted.

On Linux, deleting a file removes its directory entry, but the
filesystem does not release its allocated blocks while a process still
has the file open. The space is released only after the last open
reference is closed or the open file is truncated.

This explains why:

-   `df` showed the root filesystem at 100%.
-   `du` reported substantially less usage.
-   The deleted file did not appear in the application directory.
-   The running Java process continued consuming disk space.

## 6. Preventive actions

### 6.1 Avoid unbounded `nohup.out` files

Redirect application output to a dedicated log directory rather than
allowing an unbounded `nohup.out` file to accumulate.

Example:

``` bash
mkdir -p /logs/example

nohup java -jar example.jar \
  >> /logs/example/example.log 2>&1 &
```

Ensure the application user has the required permissions on the log
directory.

### 6.2 Configure log rotation

Configure `logrotate` or an equivalent log-management mechanism with:

-   A maximum log-file size.
-   Appropriate rotation frequency.
-   A defined retention period.
-   Compression of older logs, where appropriate.
-   Monitoring and alerting for log growth.

For applications writing directly to standard output/error, ensure the
rotation mechanism handles open file descriptors correctly.
Rename-and-create rotation alone does not make a process reopen its
output file. Use an appropriate reopen mechanism or managed logging
configuration.

### 6.3 Investigate excessive logging

Review `BulkErrorMarking.jar` for:

-   Repeated error messages inside processing loops.
-   Excessive per-record or per-transaction logging.
-   Unhandled exceptions causing repeated stack traces.
-   Debug logging enabled in production.
-   Retry loops generating repeated output.

### 6.4 Monitor filesystem utilization

Monitor root filesystem utilization and configure alerts before the
filesystem reaches critical levels.

Suggested checks:

``` bash
df -h /
sudo du -xhd1 / 2>/dev/null | sort -h
```

If `df` and `du` show a significant discrepancy, check for deleted files
held open by processes:

``` bash
sudo find /proc/[0-9]*/fd -type l -lname '*deleted*' \
  -printf '%p -> %l\n' 2>/dev/null
```

Inspect a specific process descriptor:

``` bash
sudo stat -Lc '%n : %s bytes' /proc/<PID>/fd/<FD>
```

## 7. Operational cautions

-   Do not kill or restart production processes merely to reclaim disk
    space before identifying the process and understanding its role.
-   Do not truncate an open file until its contents have been confirmed
    as no longer required.
-   Do not assume every deleted-but-open file is safe to truncate; it
    may contain application data or evidence needed for investigation.
-   Run diagnostic commands with appropriate privileges.
-   Record the process ID, application name, file path, size, and
    cleanup action in the incident/change record.

## 8. Conclusion

The root filesystem reached 100% utilization because
`example.jar` retained an open file descriptor to a deleted
`nohup.out` file of approximately 63.44 GB (59.1 GiB).

The file was identified through `/proc`, and its open file descriptor
was truncated after verification. This reclaimed disk space without
restarting the application.

The long-term corrective action is to implement controlled application
logging, log rotation, and filesystem monitoring.
