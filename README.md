# api-testing-postman

A Postman collection that tests a **seamless wallet API** for iGaming:
[igaming-wallet-mock](https://github.com/alex-druz/igaming-wallet-mock).

Every request to the wallet has to be signed with HMAC-SHA256. The collection does this on its own,
in a pre-request script, so the requests can be sent one by one or as a full run.

[![postman](https://github.com/alex-druz/api-testing-postman/actions/workflows/newman.yml/badge.svg)](https://github.com/alex-druz/api-testing-postman/actions/workflows/newman.yml)
![Postman](https://img.shields.io/badge/Postman-collection-FF6C37?logo=postman&logoColor=white)
![Newman](https://img.shields.io/badge/Newman-CLI-FF6C37)

## What it shows

| Topic | How |
|---|---|
| **Request signing** | A collection-level pre-request script builds `X-Timestamp` and `X-Signature` (HMAC-SHA256 of `timestamp.body`) for every request |
| **Chaining** | `Authenticate` saves `playerId` and a new `roundId`, `Balance` saves `balanceBefore`, `Bet` uses all three |
| **Assertions** | Every request checks the HTTP status, the wallet `error` code and the business result |
| **Repeatable runs** | A new `roundId` on every run, and the bet is checked against the balance before it, not a fixed number, so the collection can run many times in a row |

## The flow

```
Authenticate  →  playerId, roundId
Balance       →  balanceBefore
Bet (2 EUR)   →  balance == balanceBefore - 2
```

## How to run

1. Start the wallet mock (see its [Quick start](https://github.com/alex-druz/igaming-wallet-mock#quick-start)):

   ```bash
   python3 wallet_mock.py
   ```

2. **In Postman:** import `collections/wallet-mock.postman_collection.json` and
   `environments/local.postman_environment.json`, choose the `wallet-local` environment and click
   **Run** on the collection.

3. **From the terminal with Newman** (needs Node.js):

   ```bash
   npx newman run collections/wallet-mock.postman_collection.json \
     -e environments/local.postman_environment.json
   ```

## CI

On every push and pull request, GitHub Actions gets this repo and
[igaming-wallet-mock](https://github.com/alex-druz/igaming-wallet-mock), starts the wallet, waits for
`/health` and runs the collection with Newman. The wallet is always taken from its latest `main`,
so every run also checks the current version of the wallet.

## Project structure

```
collections/wallet-mock.postman_collection.json   requests, signing script and tests
environments/local.postman_environment.json       baseUrl and the test secret
.github/workflows/newman.yml                      CI: start the wallet, run Newman
```

## Roadmap

- [x] Signed requests: authenticate, balance, bet
- [x] Chained variables and repeatable runs
- [x] Newman in GitHub Actions: start the wallet, run the collection on every push
- [ ] Negative cases: wrong signature, expired timestamp, insufficient funds
- [ ] Idempotency: the same bet sent twice is charged once
- [ ] Win and refund, including a refund before the bet
- [ ] Data-driven run with a CSV file (several players and amounts)

## Note

The secret `test-secret` and all players are test data of the mock. This is a learning project and is not
based on any company's real API.
