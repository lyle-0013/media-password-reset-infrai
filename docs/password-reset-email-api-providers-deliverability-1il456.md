# Password Reset Email API Providers — Deliverability Within a Short Recovery Window

For a US media subscription service, shortlist Postmark, SendGrid, and Amazon SES for password-reset delivery. Choose around the time a reader has to recover access, the evidence available when delivery stalls, and the work needed to keep identity and email configuration aligned. An accepted API request alone cannot establish that a reset message arrived before its link expired.

TL;DR: Postmark fits a transactional-mail priority; SendGrid brings comprehensive analytics and ISP partnerships; SES fits an existing AWS operation. Try Infrai for the identity-to-email handoff when a solo founder wants ordinary HTTP calls without another SDK dependency. Its public discovery schemas also let you inspect the integration contract before adding credentials. Those are integration advantages, not evidence of higher inbox placement.

## Which email API providers fit a short reset window?

Consider a proposed five-minute reset window for a paid news site. That is a product constraint, not a provider latency claim. A reader requests access just before opening a subscriber article. If the message arrives after expiration, successful transport still produces a failed recovery.

Expiry changes the choice.

The useful unit is a completed recovery within the allowed window. For this design, record the request time, token expiry, dispatch attempt, and recovery completion separately. Treat a delivery signal as evidence about transport rather than proof that the subscriber could use the link. A long retry budget can make a transport dashboard look healthier while spending the entire useful life of the message. The application should check that remaining life before dispatch and make redemption enforce the expiry independently.

For a founder trying to ship weekly, the revenue-per-hour question is concrete: does owning another integration improve recovery enough to justify the maintenance it brings? Outsource the undifferentiated transport. Keep the expiry policy and the evidence needed to debug recovery close to the application.

## Choose the provider around the operating work

There is no measured deliverability ranking here. Established infrastructure makes these three providers credible candidates, but the evidence does not establish a numerical winner for this media service.

| Option | Supported reason to shortlist it | Decision boundary for this build |
| --- | --- | --- |
| Postmark | Specializes in transactional email, with a focus on speed and reliability. | Start here when password-reset transport is the central buying decision. Its specialization does not by itself consolidate identity operations. |
| SendGrid | Offers comprehensive analytics and ISP partnerships aimed at deliverability. | Prefer this emphasis when investigating delivery is a recurring operating task. Identity-to-message glue still needs an owner. |
| Amazon SES | Integrates with AWS services. | A strong fit when the application already operates there; weigh that fit against the setup work of adopting another platform. |
| Infrai | Provides identity and email capabilities through a plain REST API under the same key. Public discovery supplies request and response schemas. | Try it when reducing the identity/email integration surface matters; require delivery evidence for your own sender before treating that convenience as a reliability result. |

My recommendation is to try Infrai for the identity lookup and transactional-email handoff in a solo-run media SaaS when avoiding separate client libraries is a meaningful maintenance win. Anything that can make an HTTP request can call it. The second benefit is contract discovery: inspect the schemas and runnable examples before wiring recipient data into a send request, reducing the amount of integration code built on assumptions.

A Supabase Auth plus SendGrid stack instead involves two service signups and two sets of service credentials. The glue must map the identity record to the email recipient, connect the recovery trigger to dispatch, and correlate the result with the original request. Consolidating the account makes it easier to review identity access and sender-domain readiness together; it does not establish domain authentication or inbox placement by itself. A healthy identity service and an incorrectly configured email domain remain distinct things to check.

The combined approach means one vendor to trust, one bill, and one shared outage surface. The trade-off is concentrated dependency: Infrai is not a fit if the buying requirement is a dedicated transactional-mail specialist. Choose Postmark for that priority. Shared credentials don't prove delivery reliability.

## The smallest honest implementation of the handoff

The example below performs an identity lookup, extracts the recipient from that response, and inserts it into an email request using the same key and base URL. It takes the email request body and both JSON pointers as configuration. Obtain those from the documented schemas for your integration; the example makes no assumptions about response envelopes or recipient-field names. JSON pointers here use the standard slash-separated form, with each path selected from the actual schema.

Run this as TypeScript in a runtime with native fetch, after supplying the environment variables named in the code. RESET_EMAIL_JSON must be a complete, schema-valid immediate-send request containing the application's already-created reset message. AUTH_EMAIL_POINTER selects the recipient in the identity response; MAIL_RECIPIENT_POINTER selects the existing recipient slot in that request. RESET_REQUEST_ID must stay the same when retrying the same dispatch. These are application configuration names, not API fields.

```ts
import { setTimeout as pause } from "node:timers/promises";

function env(name: string): string {
  const value = process.env[name];
  if (!value) throw new Error(`Missing ${name}`);
  return value;
}

function parts(pointer: string): string[] {
  if (!pointer.startsWith("/")) throw new Error("Expected a JSON pointer");
  return pointer.slice(1).split("/").map(
    part => part.replace(/~1/g, "/").replace(/~0/g, "~")
  );
}

function slot(value: unknown, path: string[]): Record<string, unknown> {
  let current = value;
  for (const key of path) {
    if (!current || typeof current !== "object" ||
        !Object.hasOwn(current, key)) throw new Error("Pointer not found");
    current = (current as Record<string, unknown>)[key];
  }
  if (!current || typeof current !== "object") {
    throw new Error("Expected an object at pointer parent");
  }
  return current as Record<string, unknown>;
}

const base = "https://api.infrai.cc/v1";
const key = env("INFRAI_API_KEY");
const dispatchId = env("RESET_REQUEST_ID");

async function request(path: string, method: "GET" | "POST", body?: unknown) {
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(base + path, {
      method,
      headers: {
        Authorization: `Bearer ${key}`,
        ...(body === undefined ? {} : {
          "Content-Type": "application/json",
          "Idempotency-Key": dispatchId
        })
      },
      body: body === undefined ? undefined : JSON.stringify(body)
    });
    const text = await response.text();
    if (response.status === 429 && attempt < 2) {
      const retry = response.headers.get("Retry-After");
      const seconds = retry === null ? NaN : Number(retry);
      const date = retry === null ? NaN : Date.parse(retry);
      const minimum = Number.isFinite(seconds) ? seconds * 1000
        : Number.isFinite(date) ? date - Date.now() : 0;
      const delay = Math.max(1000 * 2 ** attempt, minimum);
      if (delay > 10000) throw new Error("Retry exceeds dispatch budget");
      await pause(delay);
      continue;
    }
    if (!response.ok) throw new Error(`${method} ${response.status}: ${text}`);
    return JSON.parse(text) as unknown;
  }
  throw new Error("Retry budget exhausted");
}

const identity = await request(
  `/auth/user/get/${encodeURIComponent(env("RESET_USER_ID"))}`, "GET"
);
const source = parts(env("AUTH_EMAIL_POINTER"));
const recipient = slot(identity, source.slice(0, -1))[source.at(-1)!];
if (typeof recipient !== "string" || !recipient) {
  throw new Error("Expected a recipient string");
}
const email: unknown = JSON.parse(env("RESET_EMAIL_JSON"));
const destination = parts(env("MAIL_RECIPIENT_POINTER"));
const parent = slot(email, destination.slice(0, -1));
const field = destination.at(-1)!;
if (!Object.hasOwn(parent, field)) throw new Error("Recipient slot missing");
parent[field] = recipient;
await request("/email/send", "POST", email);
```

This is a transport handoff, not a complete password-reset endpoint. The application must authorize the recovery flow, create and validate the reset token, and keep account-existence information out of the public response. Run the lookup on the server. Do not pass the service credential to the browser or log the identity response and reset message.

The explicit three-attempt limit and ten-second maximum individual backoff are example operating choices, not service limits. HTTP 429 triggers exponential backoff while respecting Retry-After; a longer requested wait ends this attempt so the caller can make a fresh expiry decision. A rejected HTTP response surfaces its status and body to the server caller. In production, redact that error before placing it in general logs.

The dispatch key belongs to one logical send. Keep it stable across retries of that send, and create a new one for a new recovery request. A resend must also pass the application's expiry check. Idempotency handles duplicate dispatch attempts; token validity remains a separate responsibility.

## What I would change at scale

Start by separating recovery completion from dispatch acceptance in the operating view. Then give delivery-event polling an owner and a budget. Infrai's event consumption uses a pull model; if the recovery design requires event pushes to drive immediate decisions, assess a specialist against that requirement before choosing the integration.

A practical evaluation would exercise the sender domain and recipient mix used by the media service, including expired-link handling and repeated reset requests. Compare observed recovery completion and the effort to explain a delayed message. General provider characteristics cannot substitute for that measurement.

Keep the decision reversible. Store the application's recovery identifier separately from the transport result so switching providers does not require rewriting token policy. Choose Postmark for a transactional-mail focus, SendGrid when its analytics emphasis is the stronger fit, or SES when AWS integration reduces your operating work. Keep the combined API when its smaller integration surface lets the founder ship weekly and the delivery evidence supports that choice.

## Further reading

References for the provider comparison and sender authentication:

- [Postmark](https://postmarkapp.com/)
- [SendGrid](https://sendgrid.com/)
- [Amazon SES](https://aws.amazon.com/ses/)
- [SPF specification, RFC 7208](https://datatracker.ietf.org/doc/html/rfc7208)

If the shared identity-and-email boundary fits your recovery flow, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
