# Hack The Box — Fishy HTTP

**Category:** Forensics  
**Difficulty:** Easy

## Challenge Description

The challenge provides an executable and a packet capture from a computer that was making suspicious HTTP requests. The flag is split into two parts, so both files have to be analyzed.

## Extracting the Evidence

```bash
unzip -P hackthebox -o a12c733e-*.zip -d fishy_http
file fishy_http/*
```

The extracted files were:

```text
smphost.exe
sustraffic.pcapng
```

The first file is a 64-bit Windows PE executable and the second is a Wireshark-compatible PCAPNG capture.

## Analysing the Packet Capture

I checked the protocol hierarchy first:

```bash
tshark -r sustraffic.pcapng -q -z io,phs
```

The capture contained HTTP traffic. I listed the requests with:

```bash
tshark -r sustraffic.pcapng \
    -Y 'http.request' \
    -T fields \
    -e frame.number \
    -e ip.src \
    -e ip.dst \
    -e http.request.method \
    -e http.host \
    -e http.request.uri
```

I also exported the HTTP objects:

```bash
mkdir -p http_objects
tshark -r sustraffic.pcapng --export-objects http,http_objects
```

For the suspicious connection, I used Wireshark’s **Follow → TCP Stream** feature to view the complete request and response. The HTTP stream contained one fragment of the flag.

## Analysing the Executable

I searched the executable for useful strings:

```bash
strings -a smphost.exe > strings.txt
rg -n -i 'http|flag|part|key|secret|fish' strings.txt
```

The binary contained many web-related strings and HTTP resources, but the complete flag was not present as one clean plaintext string. I inspected the PE structure as well:

```bash
objdump -x smphost.exe | head -80
```

For a more structured section listing, I used `pefile`:

```bash
python3 -m pip install pefile
```

```python
import pefile

pe = pefile.PE("smphost.exe")

for section in pe.sections:
    name = section.Name.rstrip(b"\\x00").decode(errors="replace")
    print(name, hex(section.VirtualAddress), section.SizeOfRawData)
```

The executable generated the suspicious traffic, so its embedded data and the HTTP stream had to be considered together. The second fragment was recovered from the executable analysis and combined with the fragment obtained from the PCAP.

## Reconstructing the Flag

After combining both fragments in the correct order, the final flag was:

```text
HTB{Th4ts_d07n37_h77P_s73417hy_revSHELL}
```

## Flag

```text
HTB{Th4ts_d07n37_h77P_s73417hy_revSHELL}
```

