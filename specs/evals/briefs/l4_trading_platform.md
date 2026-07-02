# Brief — Real-money trading platform (L4)

A trading platform where people trade with real money. This is the serious one.

- Users deposit funds, hold balances, place orders (market and limit) on tradable instruments,
  see live prices and their portfolio, and withdraw. Every cent must be accounted for at all
  times — balances, orders, fills, fees, withdrawals must reconcile exactly, always, provably.
- An order matching engine: orders match by price/time; partial fills; cancellation; the
  engine's behavior must be exactly specified and deterministic — disputes are settled by
  replaying what happened, not by opinion.
- Live market data in and out: users see real-time prices and their order status instantly.
- Risk controls: position limits, exposure limits, halted-instrument handling; the platform
  must be able to stop accepting risk instantly, per instrument or globally.
- Compliance is real: KYC before real-money activity, transaction records suitable for audit
  and regulator inquiry, suspicious-activity flags, complete immutable audit trail of every
  money movement and every administrative action. Assume a regulated environment.
- Operations: this runs 24/7. Monitoring, alerting, controlled deployment, disaster recovery
  with defined data-loss and recovery objectives. Support staff need tools to investigate
  user issues without unaudited access to money.
- Scale: tens of thousands of active users; bursts around market events; latency matters on
  the order path.

I care most that nothing about money is ever vague. Anywhere the spec could be read two ways
about money, that's a bug in the spec.
