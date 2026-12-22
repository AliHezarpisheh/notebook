# Iperf

The iperf series of tools perform active measurements to determine the maximum
achievable bandwidth on IP networks.

`iperf` has two major implementations, referred as `iperf2` and `iperf3`. `iperf3` is a
new implementation from scratch, with the goal of a smaller, simpler code base, and a
library version of the functionality that can be used in other programs.

`iperf3` is a measuring instrument, not a speedometer for the network.

## Mental Model

`iperf3` follows client and server architecture, so you need a server and a client. The
client generates data from memory and pushes it to the server, then it reports how many
bits moved per second.

<!-- markdownlint-disable MD013 -->

```txt
 CLIENT HOST                                            SERVER HOST
[iperf3 app] → [kernel TCP stack] → [NIC] ──────────→ [NIC] → [kernel TCP stack] → [iperf3 app]
                                          cables, switches,
                                          routers, tunnels, Wi-Fi...
```

<!-- markdownlint-enable MD013 -->

Every box in the chain can be a candidate bottleneck.

## Using `iperf3`

Install `iperf3` on botch ends:

```bash
sudo apt install iperf3  # on debian systems
sudo dnf -y install iperf3
```

The easiest way to have test the network's performance between the client and server is
to run:

```bash
iperf3 -s  # -s -> server
```

on the server and:

```bash
iperf3 -c SERVER_IP  # -c -> client
```

This will start an upload test to the server and print the result after each second, and
a summary result to the terminal.

This is an example of the output:

```bash
╰─ iperf3 -c 127.0.0.1
Connecting to host 127.0.0.1, port 5201
[  5] local 127.0.0.1 port 34320 connected to 127.0.0.1 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec  7.06 GBytes  60.6 Gbits/sec    0   1.37 MBytes
[  5]   1.00-2.00   sec  7.57 GBytes  65.0 Gbits/sec    0   1.37 MBytes
[  5]   2.00-3.00   sec  7.62 GBytes  65.4 Gbits/sec    0   1.37 MBytes
[  5]   3.00-4.00   sec  7.61 GBytes  65.4 Gbits/sec    0   1.37 MBytes
[  5]   4.00-5.00   sec  7.70 GBytes  66.1 Gbits/sec    0   1.37 MBytes
[  5]   5.00-6.00   sec  7.42 GBytes  63.7 Gbits/sec    0   1.37 MBytes
[  5]   6.00-7.00   sec  7.66 GBytes  65.8 Gbits/sec    0   1.37 MBytes
[  5]   7.00-8.00   sec  7.38 GBytes  63.4 Gbits/sec    0   1.37 MBytes
[  5]   8.00-9.00   sec  7.83 GBytes  67.3 Gbits/sec    0   1.37 MBytes
[  5]   9.00-10.00  sec  7.77 GBytes  66.8 Gbits/sec    0   1.37 MBytes
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  76.7 GBytes  65.8 Gbits/sec    0            sender
[  5]   0.00-10.00  sec  76.7 GBytes  65.8 Gbits/sec                  receiver
```

```txt
What does the above output tells you? I have send tcp segments throw all my kernel tcp
stack and it said I'm getting ~60 Gbits/sec data through. So later, if I measure 900
Mbit/s over a 1Gbit link, this baseline tells me the hosts aren't the bottleneck.
```

## How to Interpret the Result

```bash
iperf3 -c 192.168.100.100 -n 1G
Connecting to host 192.168.100.100, port 5201
[  5] local 192.168.98.30 port 55816 connected to 192.168.100.100 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec   114 MBytes   957 Mbits/sec    0    492 KBytes
[  5]   1.00-2.00   sec   112 MBytes   943 Mbits/sec    0    515 KBytes
[  5]   2.00-3.00   sec   113 MBytes   949 Mbits/sec    0    597 KBytes
[  5]   3.00-4.00   sec   112 MBytes   937 Mbits/sec    0    597 KBytes
[  5]   4.00-5.00   sec   113 MBytes   951 Mbits/sec    0    656 KBytes
[  5]   5.00-6.00   sec   112 MBytes   938 Mbits/sec    0    721 KBytes
[  5]   6.00-7.00   sec   112 MBytes   940 Mbits/sec    3    559 KBytes
[  5]   7.00-8.00   sec   112 MBytes   942 Mbits/sec    0    598 KBytes
[  5]   8.00-9.00   sec   112 MBytes   940 Mbits/sec   10    393 KBytes
[  5]   9.00-10.00  sec  11.1 MBytes  93.2 Mbits/sec    0    402 KBytes
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec  1.00 GBytes   859 Mbits/sec   13            sender
[  5]   0.00-10.00  sec  1.00 GBytes   859 Mbits/sec                  receiver
```

| Column     | Meaning                                                                |
| ---------- | ---------------------------------------------------------------------- |
| `Interval` | Each 1-second reporting window                                         |
| `Transfer` | Data moved in that window                                              |
| `Bitrate`  | Transfer ÷ time, in bits per second                                    |
| `Retr`     | TCP segments the sender had to retransmit, a sign of loss              |
| `Cwnd`     | Congestion window: how much unacknowledged data TCP allows "in flight" |

So at the third interval (2.00-3.00), 113 MBytes have got transferred between two nodes
which would be equivalent to the 949 Mbits that shows in the Bitrate. In the 9th
interval, the client should resend 10 TCP segments. In the first congestion window
report, the sender can handle 492 KBytes of unacknowledged data.

### Download Test

We can start a download test by adding `-R` reverse direction flag:

```bash
iperf -c SERVER_IP -R
```
