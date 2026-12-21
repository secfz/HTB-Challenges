# HTB — Debugging Interface

## Challenge information

- Category: Hardware
- Difficulty: Very Easy
- Archive: `a12c7367-52c3-49ff-a017-ea354a281de2.zip`

## Objective

The challenge provides a Saleae capture from an embedded device's asynchronous serial debugging interface. We need to decode the signal and recover the flag.

## Extracting the capture

```bash
unzip -l a12c7367-52c3-49ff-a017-ea354a281de2.zip
```

`unzip -l` lists the archive contents without extracting them. It shows `debugging_interface_signal.sal`.

The archive password is `hackthebox`, so we extract it with:

```bash
unzip -P hackthebox a12c7367-52c3-49ff-a017-ea354a281de2.zip
```

The `-P` option supplies the ZIP password.

## Inspecting the SAL file

```bash
file debugging_interface_signal.sal
```

`file` identifies the actual format rather than trusting the extension. The result shows that the `.sal` file is another ZIP archive.

```bash
unzip debugging_interface_signal.sal
```

This extracts `digital-0.bin`, which contains the digital signal, and `meta.json`, which contains metadata.

```bash
strings digital-0.bin | head
```

`strings` prints readable text embedded in binary data. The `<SALEAE>` header confirms that the file is a Saleae Logic Analyzer capture.

## Decoding the serial signal

Open the `.sal` file in Saleae Logic or Logic 2 and add an `Async Serial` analyzer to Channel 0.

The duration of one bit is approximately `32.02 µs`. Therefore:

```text
1 / 32.02 microseconds ≈ 31230 bits/s
```

Use these settings:

- Input channel: `Channel 0`
- Bit rate: `31230 bit/s`
- Data bits: `8`
- Parity: `None`
- Stop bits: `1`
- Inverted: `No`
- Encoding: `ASCII`

Standard rates such as `9600` and `115200` produce framing errors and unreadable output. The correct rate is approximately `31230` bits per second.

Open the analyzer's Terminal view to see the decoded messages. The flag appears near the end of the output.

## Flag

```text
HTB{d38u991n9_1n732f4c35_c4n_83_f0und_1n_41m057_3v32y_3m83dd3d_d3v1c3!!52}
```
