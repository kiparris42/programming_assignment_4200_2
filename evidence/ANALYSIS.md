# PA2 Analysis

_Your evidence is `evidence/measurements.csv` and `evidence/throughput.svg` (from
`make measure`) and `evidence/pa2-capture.pcap`. Every number below comes from
those files and from your own profile. Formulas and their symbols are in the
PA2 brief, Section 4.3._

## Our profile and how we measured

_Paste the output of `python3 ~/csc4200-course/project/pa2/etpt_relay.py
--show-profile OWNER` (the repository owner's username), the commit `make measure` recorded, and anything
unusual about your runs._


GitHub profile: kiparris42
One-way delay: 15 ms
Bottleneck rate: 1500 kbit/s
Queue size: 100 datagrams
Measured commit: d2340dbdd9e90d2efe9a5a5874eb9639764bb7f2
72 transfers completed with no reported failures

## Facts

_Fill in every value. Use your profile for the first five and your
measurements.csv for the last three. Decimal numbers to at least two decimal
places; units as named. Do not change the key names or the `etpt-facts` label:
a script reads this block._

```etpt-facts
profile_delay_ms: 15.00
profile_rate_kbps: 1500.00
d_trans_ms: 5.55
sw_predicted_kbps: 230.46
w_fill_segments: 6.41
sw_measured_kbps: 211.90
plateau_kbps: 1445.10
plateau_window: 8
```

## Q1. Your segments on the wire

_From your capture, decode the header of the SYN, of the ACK that answers it,
and of the first data segment, field by field (give the frame numbers). Then
verify the first data segment's checksum: show the one's-complement sum of the
eight 16-bit header words with CHECKSUM taken as zero, and combine it with the
payload's sum (your own code may compute that part; say so). Finally: UDP
already has a checksum, so why does ETP-T need its own? (Think about where the
relay sits.)_

frame 1 syn frame 2 ack frame 3 data


| Field | Frame 1: SYN | Frame 2: ACK | Frame 3: Data |
|---|---|---|---|
| Source port | 60085 | 7000 | 60085 |
| Destination port | 7000 | 60085 | 7000 |
| Version | 1 | 1 | 1 |
| Flags | `0x01` (SYN) | `0x02` (ACK) | `0x02` (ACK) |
| Reserved | 0 | 0 | 0 |
| Sequence number | 0 | 1 | 1 |
| ACK number | 0 | 1 | 1 |
| Payload length | 0 | 0 | 1024 |
| Checksum | `0xFEFE` | `0xFEFB` | `0x2D72` |



payload sum done programmatically

0x0504 - header sum
0xCD89 - payload sum 

0xD28D - combined sum
0X2D72 - one's compliment

0X2D72 - captured checksum

Sum including checksum 0xFFFF



udp - datagram protection
etp checksum - end to end protection
if the etp data becoems corrupted at the relay the outgoing udp checksum can still be valid


## Q2. The window and the bandwidth-delay product

_Describe your loss-0 curve. Compare it, window by window, with
min(W x stop-and-wait goodput, bottleneck capacity for file data). Where does it
stop growing, and how does that compare with w_fill_segments? Your plateau is
what fraction of the capacity line, and where does the rest go?_

zero loss curve - goodput increases from 211.9 kbit/s at W = 1 to 1445.1 kbit/s at W = 8 almost stays constant through W = 64 then drops to 564.1 kbit/s at W = 128


| Window (W) | Predicted (kbit/s) | Measured (kbit/s) |
|---|---:|---:|
| 1 | 230.46 | 211.9 |
| 2 | 460.92 | 434.4 |
| 4 | 921.84 | 882.5 |
| 8 | 1476.92 | 1445.1 |
| 16 | 1476.92 | 1445.0 |
| 32 | 1476.92 | 1445.0 |
| 64 | 1476.92 | 1445.1 |
| 128 | 1476.92 | 564.1 |

stops gorowing at 8 calculated w_fill_segments is 6.41

Plateau is 1445.1 kbit/s which is 97.85% of theoretical maximum of 1476.92 kbit/s

practical inefficiencies explain why it falls short
overhead
processing delays
connection setup / shutdown
scheduling delays

## Q3. Stop-and-wait

_Compare sw_measured_kbps with sw_predicted_kbps. Account for the difference:
what does the formula leave out that your real system does?_

predicted: 230.64 kbit/s
measured: 211.90kbit/s
difference: 18.56kbit/s
            8.05%

practical overhead

## Q4. Loss, Go-Back-N and the queue

_How do 1% and 5% loss change goodput at small and large windows? Why does
Go-Back-N suffer more at large windows? Look at W = 128: what happened even at
loss 0? Use the fwd_dropped_queue and retransmissions columns, and say what a
sender would need to do to avoid it._


| Window (W) | 0% Loss (kbit/s) | 1% Loss (kbit/s) | 5% Loss (kbit/s) |
|---|---:|---:|---:|
| 1 | 211.9 | 204.3 | 168.0 |
| 8 | 1445.1 | 1064.1 | 541.2 |
| 64 | 1445.1 | 804.4 | 105.5 |
| 128 | 564.1 | 285.9 | 80.0 |

w = 1 good put decreases as loss increases
2 = 64 severe decrease

b) large window = resending many packets 

c) queue filled up

d) how to prevent

smaller windows and pacing packet transmissions

## Q5. The timer

_Using the srtt_ms and rto_ms columns, explain how your RTO relates to your round
trip at small windows and at W = 64, and why it changed. What does Karn's rule
protect against? What would happen in your profile with a fixed RTO of 20 ms,
and with a fixed RTO of 2 s?_


| Loss | Window (W) | SRTT (ms) | RTO (ms) |
|---|---:|---:|---:|
| 0% | 1 | 37.70 | 100.00 |
| 0% | 64 | 313.75 | 639.69 |
| 1% | 1 | 34.95 | 100.00 |
| 1% | 64 | 314.11 | 639.67 |
| 5% | 1 | 37.79 | 100.00 |
| 5% | 64 | 87.96 | 278.03 |

a) larger window = m ore queued packets
more queueing => higher RTT
higher RTT -> higher RTO

B)
accounts for RTT variaablity 
prevents premature retransmissions
minimum RTO is 100ms

C)
protects against ambigiuous ACKs after retrasnsmission
prevents inaccurate RTT estimates
Excludes retransmitted segments from RTT sampling

D) at 20 ms it would exhitbit unnecessary retransmissions and at 2 seconds it would have slow recovery from packet loss

E) from potentially less sustained queueing 
Karn's rule changes which RTTs samples are collected
