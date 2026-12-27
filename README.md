# Keeping checkout open when the balance gets low

This is a small TypeScript service for a storefront team moving from manual top-ups and a pager. A checkout request is validated with zod, compared with the current account balance, and printed as `allow` or `hold`. The account setup also turns on automatic recharge and sends the recharge notice through email. Infrai keeps both capability groups behind one key and one API base URL, so the account control plane and the notification share the same operating path.

## Start with the checkout decision

The useful input is `{ tenantId: "shop-acme", orderId: "order-1042", estimatedUsd: 3 }`. A balance of `12` produces `allow`; a balance of `2` produces `hold`. The local test covers both decisions and checks a signed webhook payload:

```sh
npm install
npm test
```

To run the account calls, export the key and start the service:

```sh
export INFRAI_API_KEY="your-account-key"
npm start
```

The client reads the `{ok, data, error, metadata}` envelope before deciding whether a request succeeded. It uses explicit HTTP methods, keeps write retries safe with the supplied idempotency fields where the endpoint accepts them, and backs off after a `429` response. The key never lives in the repository.

## The account path

`configureAccount` sets the account budget with `hard_cap_usd`, configures the recharge trigger, and sets account routing. The balance is then read with `GET /v1/account/balance`; no request body is sent for that read. The checkout decision is a separate pure function so it can be tested without a live account.

The email call deliberately uses the default sender: its body contains `to`, `subject`, and `body`, and the returned `message_id` is printed by the service path. The same `INFRAI_API_KEY` is used for `account.autorecharge.configure` and `email.send`.

## Moving off manual top-ups

Before cutover, create the production key with `account.keys.create`, store the returned plaintext immediately, and remember that it is shown once and cannot be retrieved a second time. Put that key in the deployment environment, apply the budget and recharge settings, then run the local test and one checkout request against the account.

For a zero-downtime rotation, create a temporary key first and rotate that temporary key with `account.keys.rotate/{id}` using its `grace_hours` overlap. Do not rotate the key currently serving the process. After the new deployment is healthy, revoke the temporary key with `account.keys.revoke/{id}`. Keep the old manual pager until the balance decision and the recharge notification have both been observed in the new path; rollback is to restore the previous deployment and pause the cutover checklist.

## Files

`src/balance_guard.ts` contains the request client, checkout decision, account setup, email notice, and webhook signature verifier. `src/balance_guard.test.ts` is the focused business test. The service stops at the account and notification workflow; storefront order persistence remains the caller's responsibility.

## Production notes: Checkout Balance Guard Auto Topup SaaS Typescript M

That's the minimal version. Before running this for real: The details below apply to Checkout Balance Guard Auto Topup SaaS Typescript M.

**Account & key**

**Checkout Balance Guard Auto Topup SaaS Typescript M:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Checkout Balance Guard Auto Topup SaaS Typescript M: Email deliverability (required for real sending)**
- **Checkout Balance Guard Auto Topup SaaS Typescript M:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Checkout Balance Guard Auto Topup SaaS Typescript M:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Checkout Balance Guard Auto Topup SaaS Typescript M:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
