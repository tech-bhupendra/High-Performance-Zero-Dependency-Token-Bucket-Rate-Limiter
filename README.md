# 🪣 ratelimit-token-bucket

A zero-dependency Node.js API protection engine that implements a native, sliding-window token bucket algorithm to mitigate API route abuse and brute-force vector sequences.

## 🧠 Architectural Insights
- **Memory-Efficient Time Deltas**: Instead of running background setInterval timers for thousands of users, it calculates token refills on-the-fly using the exact time difference between requests.
- **Defensive API Guarding**: Integrates structural state evaluation to serve clean `HTTP 429 Too Many Requests` indicators instantly when a network block surpasses allowances.

## 🚀 Execution & Verification
1. **Initialize the Server Instance**:
   ```bash
   node server.js
   ```

2. **Test Normal Execution Handling**:
   ```bash
   curl -X POST http://localhost:3000/api/redeem \
     -H "Content-Type: application/json" \
     -d '{"voucherCode": "PROMO2026"}'
   ```

3. **Simulate a Brute-Force Rate Limit Attack**:
   Fire multiple rapid requests in a row. By the 6th rapid call, you will observe the security shield engage live:
   ```bash
   for i in {1..6}; do curl -i -X POST http://localhost:3000/api/redeem -H "Content-Type: application/json" -d '{"voucherCode": "WRONG_CODE"}'; done
   ```

