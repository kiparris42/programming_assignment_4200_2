# PA2 Design — ETP-T

_One to two pages. Short, specific answers beat long general ones. Every section
should be true of the code you submit. Delete these italic prompts when you write._

## 1. Architecture

Etpt.py holds the segment codec and transport_etpt.py holds the transport. Transport_etpy.py calls the socket and etpt.py file. The sending connection states are base, snd_next, outstanding, timer_deadline, srtt, rttvar, rto, and retry_count. The receiver states are rcv_next, buffer, peer_fin, and last_rx.

## 2. Segments and the checksum

You build a segment by packing a header with a checksum of 0, calculating the checksum with the header and payload, and then re-packing with the header, checksum, and payload. The checks in 6.1  (short, checksum_failure, and invalid, in that order) happen in decode(). We tested the checksum by making it calculate 4c3b when given the example in EPT-T Specification. 

## 3. The sender: window, timer, Go-Back-N

A segment is only sent while snd_next < base + window, and an ACK slides base forward. The timer starts when a segment is sent, restarts when an ACK slides base forward, and stops when nothing is outstanding. Old ACKs fail the conn.base < ack_num <= conn.snd_next check and are ignored. Corrupted ACKs fails checks in decode(), but they are counted and dropped instead of being fully ignored. 

## 4. The retransmission timeout

SRTT starts out at the RTT sample, and after every sample, 7/8 of the data comes from the previous estimate and 1/8 comes from the newest measurement. RTTVAR starts out as RTT/2, and after every sample, it becomes the sum of 3/4 of the old RTTVAR value and 1/4 is SRTT - the newest RTT sample. RTO is calculated with RTO = SRTT + K * RTTVAR, but it has a set minimum and maximum. Only original segments and not retransmitted give RTT samples. The outstanding connection state stores whenever a segment has been retranmitted. RTO will double after each timeout until it gets to max time of 60 seconds.

## 5. The receiver

In order, we deliver the payload, advance rcv_next, and set peer_fin = true on a FIN segment. Duplicates and out-of-order segements are discarded, as it is most simple implementation. These still send an ACK afterwards though to avoid retransmitting forever.

## 6. Opening and closing

If SYN is lost, the timer retransmits it. If FIN is lost, it gets retransmitted using stored flags. If the last ACK is lost after, the peer retransmits the FIN, and the linger lets the connection re-ACK it. Because connections start at segment 0, anyone who knows the peer address and port can inject segments.

## 7. Toward the project

Each direction has its own numbering, and process_one_event handles ACKs and incoming data together, so a side can send while receiving. However, the specification only allows for one connection, and it has no congestion or flow control. PA1 assumes multiple connections with a socket per connection.

## 8. Testing

We tested the checksum before make check by making sure its output was 4c3b. The first bug found was that the padding didn't work because it wasn't in bytes, which was an easy fix by using b"\x00" instead of "\x00". Other bugfixing was done through asking Claude AI, which found a lot of formatting mistakes like indentations and try excepts.
