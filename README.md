# ParchiFlow
A hospital queue prototype. One parchi (token) lets a patient track their place at registration, the doctor’s desk and pharmacy without having to stand in line.

**[Try the public demo](https://parchiflow-demo.adorabledrake1.chatgpt.site)** · No sign-in, real payments or patient details required. Open the patient and staff views in separate tabs of the same browser to try a shared queue.

## Run the MERN edition
Requirements: Node.js 22+ and a running MongoDB instance. Use a fresh local database; no files or usernames are taken from real patients.

```sh
npm ci
npm test
npm run build
MONGODB_URI=mongodb://127.0.0.1:27017 PARCHI_DEMO=1 npm start
```

Open http://127.0.0.1:3000. On Windows PowerShell, set `$env:MONGODB_URI` and `$env:PARCHI_DEMO` before `npm start`. The server binds to loopback by default. Without demo mode, starting the server requires separate `RECEPTION_CODE`, `DOCTOR_CODE`, `PHARMACY_CODE`, and `BILLING_CODE` values of at least 12 characters; that does not make the prototype suitable for real patient data.

## Try it
1. Open Patient and select cash to join reception, or simulate online payment to skip the receipt counter.
2. In a separate tab, open Staff and pick Reception. Call and complete any seeded tokens ahead of your token. Then call your token and confirm the simulated cash payment.
3. Open the Doctor role, advance the doctor queue, and complete your visit. In the original patient tab, request pharmacy pickup and choose cash or simulated online.
4. In the Pharmacy role, mark the next order ready (advance the seeded order if needed); the patient page shows a pickup alert. Confirm handover once the patient arrives.
5. Open Display to see exactly what the waiting room would see: token numbers and counts, no personal details.

## What to study
- React: role-specific portal state and the three-stage patient journey in `src/main.jsx`.
- Express and Node: HTTP and Socket.IO setup in `server/node.mjs`.
- API and queue logic: `server/api.mjs` checks session identity; `server/queue.mjs` checks the role and station, advances stages and calculates position.
- MongoDB: `server/mongo.mjs` stores queue state and expiring sessions. Writes compare the expected version and retry so concurrent staff actions cannot call a token twice.
- Hosted public demo: same React code and API rules, Cloudflare Worker and D1 with two-second refresh while visible rather than Socket.IO. Node edition emits a data-free Socket.IO event on each change, then clients fetch their own authorized view.
- Testing: `npm test` exercises the SQL-backed API. Set `PARCHI_TEST_MONGO` to a local MongoDB test URI to also verify actual MongoDB persistence and the Socket.IO event over Express. The integration test uses its own temporary database.

No real UPI/payment processing, medical data, background push, hospital integration, or clinical triage. The demo flags an approaching turn only while the patient page is open. Real deployment would need proper hospital identity management, auditing, security and accessibility review, and validation with staff.

## Visual design
This edition takes its visual cue from a printed parchi: perforations, register numbers, warm paper, and orange signage. The three-stop journey uses a line-diagram convention; the waiting-room view borrows the text hierarchy of a departure board. Status text always accompanies color. The reference research was [Transport for London’s interchange signing standards](https://content.tfl.gov.uk/tfl-interchange-signs-standard.pdf) and the [GOV.UK Design System’s task list](https://design-system.service.gov.uk/components/task-list/) and [status guidance](https://design-system.service.gov.uk/components/tag/). No artwork from those sources is reused.

## Public billing demo
On the staff sign-in screen, choose **Billing** and try the demo role. You can edit the sample fees and toggle simulated online payment for reception or pharmacy; cash stays available. The public instance uses a separate practice workspace per browser. Tabs in that browser share the demo queue. For deployments using the local Node server with demo mode disabled set four role codes: RECEPTION_CODE, DOCTOR_CODE, PHARMACY_CODE and BILLING_CODE (not payment credentials). See [the payment pilot checklist](PAYMENT-PILOT.md) before considering real money or patient data.
