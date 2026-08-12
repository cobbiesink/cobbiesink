# Hi, I'm Rafael

I build and run a home lab in Lisbon: 17 services on one machine, reachable only over a
private tunnel, with passkeys in front of anything that changes state. Then I built a
dashboard on top of it, because a pile of services is not the same as knowing how your
house and your life are doing.

**What I care about when I build things**

- **Measure, do not look.** A screenshot proves nothing. Content that looked fine was
  clipping 65 pixels; idle "flicker" turned out to be a full repaint every 30 seconds. Both
  were found with a number, not an opinion, and fixed down to one DOM mutation per minute.
- **Prove the recovery, not the backup.** Two independent backup copies, a monthly drill that
  actually restores files, and a runbook rehearsed on a clean machine. That rehearsal found
  the restore script had been broken for weeks. Nothing else would have.
- **Honest interfaces.** Anything that is a placeholder says so, permanently, until the
  hardware exists. A dashboard that lies once cannot be trusted again.
- **Local when it matters.** The assistant runs on my own GPU. Receipts, calendars and
  balances never leave the machine.

**Currently**

Working through the things a home lab teaches you about operations that no tutorial does:
what breaks silently, what only fails on the day you need it, and how much of reliability
is just refusing to trust your own assumptions.

📓 [homelab](https://github.com/cobbiesink/homelab) — the architecture and the decisions,
including the ones that were wrong

---

*Portuguese, based in Lisbon. Most of what I know came from breaking something that was
working fine.*
