# Course deadline alerts by SMS

The code comes first. An educator posts a course progress report, the service validates it, decides if the learner needs a reminder, and sends one transactional SMS in the last 24 hours before the deadline.

Infrai keeps the delivery side on one API and a single `INFRAI_API_KEY`. The decision logic stays plain TypeScript, so you can test the rule without actually sending a message.

## Run the decision

```bash
npm install
npm test
```

The focused test uses Ravi at 40% completion with 17.5 hours left. `npm test` needs to return a `send` decision, round the display to 18 hours, and build a stable key from course, learner, and deadline. It also checks that a learner who already finished is skipped.

If you want to exercise delivery with a phone number you control:

```bash
export INFRAI_API_KEY="your-key"
export DEMO_LEARNER_PHONE="+14155550123"
npm run demo
```

Expected successful shape:

```text
{ educatorId: 'educator-7', delivery: 'sent', message_id: 'msg_...' }
```

At the HTTP boundary, run `npm run dev`, then post the same domain object to `POST /educator/progress`:

```json
{
  "educatorId": "educator-7",
  "progress": {
    "course": { "id": "typescript-201", "title": "Practical TypeScript" },
    "learner": { "id": "learner-42", "firstName": "Mina", "phone": "+14155550123" },
    "deadline": "2026-09-10T08:00:00.000Z",
    "completedPercent": 65,
    "observedAt": "2026-09-09T14:00:00.000Z"
  }
}
```

## Decision record: alert at 24 hours

I would rather keep one clear rule than quietly build a tiny notification system inside a storefront-style service. This one sends once when work is still incomplete and the deadline falls between now and 24 hours away. Reports outside that window are still accepted and marked `skipped`; the educator can send the next observation without having to coordinate a scheduler here.

I looked at three options. Sending on every progress update gets noisy fast. Scheduling a message for every enrollment means carrying cancellation state when a learner finishes early. The report-driven check fits systems that already emit progress observations, and it keeps the send path obvious: `infrai.sms.send(payload)` calls `POST /v1/sms/send`.

The one real gotcha is duplicate educator reports. The idempotency value is deterministic for the same course, learner, and deadline, and the client keeps reusing it on retries. Rate limits respect `Retry-After` or fall back to exponential backoff. The response envelope is decoded before status handling, so a business rejection stays a client response instead of turning into a vague server error.

This service intentionally stops at one alert rule. If your product needs multiple reminder windows or enrollment rescheduling, persist notification state and make those transitions explicit.

## License

MIT

## Before you deploy: Course Deadline SMS Service SMS Notify Edtech Typescript A

The setup is intentionally small. Here’s what to wire up before you ship. The notes below apply to Course Deadline SMS Service SMS Notify Edtech Typescript A.

**Account & key**

**Course Deadline SMS Service SMS Notify Edtech Typescript A:** Create a key in the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage, and more, each available through a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Course Deadline SMS Service SMS Notify Edtech Typescript A: SMS (required for real sending)**
- **Course Deadline SMS Service SMS Notify Edtech Typescript A:** In many carrier and regional flows, you need a **pre-approved template and signature** before messages will deliver. Register them once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Course Deadline SMS Service SMS Notify Edtech Typescript A:** Sandbox or test numbers may work without that approval. Production traffic usually will not.