# PA2 — ETP-T: a Reliable Transport over UDP

**Team:**  Kaylen Parris, kiparris42, CSC 4200
           Peyton Seagraves, Peyton-Seagraves, CSC 4200
**Language:** Python
**Our profile:** _one-way delay ___ ms, bottleneck ___ kbit/s — the repository owner's (from `etpt_relay.py --show-profile OWNER`)_
**Submitted commit:** _the SHA you paste into Canvas_

## Build and run

```
make build
./etpt-recv --port 7001 --out scratch/copy.bin                     # terminal 1
python3 ~/csc4200-course/project/pa2/etpt_relay.py --listen 7000 \
        --to 127.0.0.1:7001 --profile OWNER                        # terminal 2
./etpt-send --host 127.0.0.1 --port 7000 --file scratch/small.bin --window 16   # terminal 3
```

_Replace this with anything else a grader needs: dependencies you installed, the
Python or gcc version you used, how to run your own tests._

## What works and what does not

All tests seem to work except S06 and S11. Someone seems to go wrong with SRTT, RTTVAR, and RTO estimations as the RTO didn't seem to double and RTO was at 363 ms instead of the expected 100 ms.



## Who did what

Kaeyln Parris: Connection, set_window(), send_all(), handle_ack(), handle_timeout(), most of process_one_event(), stats() and analysis
Peyton Seagraves: etpt.py, listen(), accept(), connect(), receive_handler of process_one_event(), recv_exact(), and close(), DESIGN.md and README.md

## Files

| File | What it is |
|---|---|
| `src/etpt.recv.py" | unchanged file for recv functions
| `src/etpt.send.py" | unchanged file for sending functions
| `src/etpt.py" | Checksum, encoding, and decoding for segments
| `src/transport_etpt.py" | The EPT-T protocol that replace TCP from PA1
| `src/transport.py" | unchanged file for importing transport protocol
| `DESIGN.md` | design document |
| `AI_USE.md` | AI-use disclosure and log |
| `evidence/pa2-capture.pcap` | loopback capture of one transfer through the relay |
| `evidence/measurements.csv` | the full measurement sweep for our profile |
| `evidence/throughput.svg` | the plot the sweep produced |
| `evidence/ANALYSIS.md` | our analysis |

---

## Authorship statement

Each of us who signs below is an author of this submission. Except where this
README or `AI_USE.md` says otherwise, we wrote, or rewrote and understand, every
part of it — code, documents and evidence — and each of us can explain any line of
it to the instructor or GTA. Each of us is responsible for its correctness,
including any part a generative AI tool helped us produce. Our use of AI tools is
disclosed in full in `AI_USE.md`. The capture and measurements in `evidence/` come
from our own programs, run by us. _Every member signs on a line of their own;
add a line for each member._

**Signed:** Kaeyln Parris  **Date:** 12/4/2026
**Signed:** Peyton Seagraves  **Date:** 12/4/2026
