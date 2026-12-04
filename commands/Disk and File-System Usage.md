# Disk and File-System Usage

### Display Directory Usage

```bash
du
```

### Human-Readable Disk Usage

```bash
du -h
```

#### In Gb

```bash 
df -BG
```

or

```bash
df -BG | column -t
```

### Current Directory Usage

```bash
du -sh .
```

### Size of Each Directory

```bash
du -sh ./*/
```

### Display Immediate Subdirectory Usage

```bash
du -h --max-depth=1
```

Example:

```bash
du -h --max-depth=1 /opt/alfresco
```

In background, in the output files

```bash
nohup du -h --max-depth=1 . > "disk_usage_$(date +%Y%m%d_%H%M%S).log" 2>&1 &
```

### Display File-System Usage

```bash
df
```

### Human-Readable File-System Usage

```bash
df -h
```

### Display All File Systems

```bash
df -a -h
```

### Display Total Disk Usage

```bash
df -h --total
```

---

