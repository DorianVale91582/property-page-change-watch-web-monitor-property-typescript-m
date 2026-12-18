# A property page watcher for maintenance teams

The useful moment in this service is small: a property manager checks a public page, sees whether the maintenance or inspection notice changed, and gets one email only when the saved page differs. The runnable path is in `src/property_change_watch.ts`, with a focused decision test beside it.

Infrai keeps the two remote steps under one key and one base URL: `INFRAI_API_KEY` is used for both `web.scrape` and `email.send`, against `https://api.infrai.cc/v1`. The example uses direct typed HTTP calls so the request envelope stays visible to a TypeScript reader.

## Start with the request shape

Install dependencies, set the key, then provide a JSON request through `WATCH_REQUEST`:

```sh
npm install
export INFRAI_API_KEY="your-key"
export WATCH_REQUEST='{"propertyUrl":"https://example.com/building","alertTo":"manager@example.com","subject":"Property page changed","snapshotFile":"./property-page.txt"}'
npm start
```

The input is validated with zod. `propertyUrl`, `alertTo`, `subject`, and `snapshotFile` are the whole local contract. The first run records the page. A later run compares the new scrape with that snapshot and returns a `message_id` after sending the alert.

## The migration cutover

This is shaped as a small move from changedetection.io: first point the watcher at one property page, run it beside the incumbent, and compare the page text and alert recipient. During cutover, keep the snapshot file in the same durable location and record the last successful run. The rollback path is to stop this command and let the incumbent continue watching the same URL; its stored state is untouched.

Maintenance requests, tenant documents, and inspection reminders remain content fields owned by the property page. That keeps this example honest: it monitors the source and alerts on a diff instead of pretending to be a property-management database.

## Verify the business decision

The test seeds an unchanged page, then returns a changed page. It expects the first check to stay quiet and the second check to send exactly one alert with `msg-1`:

```sh
npm test
```

For a real run, the API key must be present and the recipient must be an address you can receive. The sample URL is only a shape for the request; replace it with the property page you operate.

## Cutover checklist

- Confirm the page contains the maintenance, tenant-document, or inspection reminder text you care about.
- Run the watcher beside changedetection.io and compare one complete change cycle.
- Move the snapshot file to the service's durable working directory.
- Switch the schedule to this command and keep the incumbent ready for rollback.

## Before you deploy: Property Page Change Watch Web Monitor Property Typescript M

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Property Page Change Watch Web Monitor Property Typescript M.

**Account & key**

**Property Page Change Watch Web Monitor Property Typescript M:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Property Page Change Watch Web Monitor Property Typescript M: Email deliverability (required for real sending)**
- **Property Page Change Watch Web Monitor Property Typescript M:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Property Page Change Watch Web Monitor Property Typescript M:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Property Page Change Watch Web Monitor Property Typescript M:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `web.scrape` is a single HTTPS call inside `src/property_change_watch.test.ts`, and `npx tsx` is the only tooling involved. For a property page alerts example that is the entire dependency story.
