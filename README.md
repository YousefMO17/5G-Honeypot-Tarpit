# 5G Core Honeypot & TCP Tarpit 🍯

A small **deception and active-defense lab**. It listens on TCP port 2222, presents a fake 5G core router admin banner, logs the password an intruder tries, then holds the connection open and drips data slowly to tie up automated scanners.

> ⚠️ **For education and authorized lab environments only.** Run it on networks you own or have written permission to test. Do not expose it to the internet without understanding the legal and operational risks.

## How it works

```mermaid
sequenceDiagram
    participant A as Scanner / attacker
    participant H as tarpit.py :2222
    A->>H: TCP connect
    H-->>A: Fake "5G Core Router" banner + Password:
    A->>H: Password attempt
    Note over H: Log source IP + attempted password
    loop every 10 s
        H-->>A: "......"
    end
    A--xH: Disconnect (logged)
```

## Run it

**Python**

```bash
python3 tarpit.py
# in another terminal, play the attacker:
nc localhost 2222
```

**Docker**

```bash
docker build -t 5g-honeypot -f dockerfile .
docker run --rm -p 2222:2222 5g-honeypot
```

## What I learned

- TCP socket lifecycle in Python (`bind`, `listen`, `accept`, `SO_REUSEADDR`)
- Why tarpits work: automated tools wait on open sessions instead of moving on
- Deception as a detection signal: any connection to a fake service is suspicious by definition

## Known limitations

- **One intruder at a time:** the tarpit loop runs on the main thread, so a second connection waits until the first drops. A threaded or `asyncio` version is the next step (my [5G signaling trap](https://github.com/YousefMO17/5g-signaling-trap) uses threads).
- Logs go to stdout only; no structured log file yet.
- Attempted passwords are printed in clear text, so treat the output as sensitive.

## Roadmap

- [ ] Handle many connections with `asyncio`
- [ ] Write JSON logs and ship them to a SIEM (e.g. Wazuh or Elastic) with an alert rule
- [ ] Map observed behaviour to MITRE ATT&CK techniques (e.g. T1110 Brute Force)
- [ ] Rate-limit and cap concurrent tarpit sessions
