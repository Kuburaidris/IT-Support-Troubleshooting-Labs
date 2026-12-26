
# Lab 001 — Default Gateway Connectivity Testing

## 1. Objective

To identify my computer's default gateway and verify local network connectivity using macOS Terminal.

## 2. Technical Environment

- Operating system: macOS
- Tool: Terminal
- Lab type: Hands-on network diagnostic exercise
- Date completed: December 26, 2026

## 3. Diagnostic Procedure

### Step 1: Identify the default gateway

I opened Terminal and executed the following command:

```bash
route -n get default
```

This command displayed the default network route, allowing me to identify my router's IP address.

### Step 2: Test gateway connectivity

I used the ping command to send four ICMP echo requests to my default gateway.

```bash
ping -c 4 192.168.2.1
```

The `-c 4` option specifies the number of requests to send on macOS.

## 4. Diagnostic Results

| Metric | Result |
|---|---|
| Packets transmitted | 4 |
| Packets received | 4 |
| Packet loss | 0.0% |
| Minimum latency | 3.275 ms |
| Average latency | 5.753 ms |
| Maximum latency | 12.690 ms |

## 5. Findings

All four ping requests received successful replies, with 0% packet loss.

This confirmed that my default gateway was reachable during the test.

However, successful communication with the default gateway does not necessarily confirm internet connectivity or DNS functionality.

## 6. Troubleshooting Considerations

If the test had returned packet loss or request timeouts, my next steps would include:

- Verifying the network connection.
- Checking the computer's IP configuration.
- Confirming the default gateway address.
- Repeating the connectivity test.
- Investigating potential network issues before determining the root cause.

These are proposed troubleshooting steps, not additional tests performed during this lab.

## 7. Lessons Learned

- How to identify a default gateway on macOS.
- How to use ping to test network connectivity.
- How to interpret packet loss and latency.
- The importance of investigating further before assuming the cause of a network issue.
- The difference between local network connectivity and internet connectivity.

## 8. Skills Demonstrated

- Network diagnostics
- Command-line navigation
- ICMP connectivity testing
- Technical results interpretation
- Structured troubleshooting
- Technical documentation

## 9. Conclusion

This hands-on exercise helped me understand how default gateways support network communication and how basic diagnostic commands can be used to investigate connectivity issues.

**Lab status: Completed**
