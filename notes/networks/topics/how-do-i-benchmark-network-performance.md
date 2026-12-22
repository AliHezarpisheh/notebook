# How Do I Benchmark Network Adapter Performance using Iperf

Network adapter performance issues or unexpected speed throttling are commonly caused by
local network bottlenecks, driver configurations, VPN services, or Wi-Fi priory settings
rather than adapter hardware defects. By establishing a point-to-point connection and
running a benchmarker, we can isolate network bottlenecks and confirms wether the
adapter is reaching its expected throughput.

> 🔌 A network adapter is the piece of hardware that lets a computer plugs into a
> network.

## Isolate the Issue to the Lowest OSI Layers

When you receive no network connection at all, try different ethernet cable, switch
port, or bypass any devices and connections between the computer's network port and the
ethernet switch. Intermediary devices and connections can cause reduced network
reliability.

After that, check that the system is receiving an IP address.

```bash
ip -br -a -4
```

We can check for local network connectivity by pinging a local resource like the router.

If there are performance related issues, start by direct connections to local network
devices (like ethernet switch) on test the connections in isolation.

For local network performance testings you should use a tool (preferably iperf3).

## Tools

- [iperf](../tools/iperf.md)
