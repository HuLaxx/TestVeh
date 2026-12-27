# VEH

An interactive e-bike rental demo that covers the whole ride: find a bike, compare charge and range, reserve it, unlock it, ride, return it, and see your trip history.

**Live:** [vehical.hulax.uk](https://vehical.hulax.uk/)

Everything in it is made up: the bikes, stations, battery levels, routes and fares. It can't unlock a real bike or take a payment.

## What you can do

- Browse 8 bikes across 5 stations, filtered by type (city, cargo, sport) and station, with battery, estimated range and fare
- Reserve a bike for 10 minutes. You can cancel the hold, and it expires on its own.
- Walk to the station, unlock, and watch the ride play out on a schematic map. Distance, battery, remaining range and fare update as you go, and you can pause and resume.
- Return the bike and get a trip summary. Your history is kept in local storage.

The ride runs on a 20× clock so you don't have to wait. The model rules are in `site/motion-model.mjs`, the UI in `site/motion.js`, and the styles in `site/motion.css`.

## Run it

```bash
python -m http.server 4173 --directory site    # http://localhost:4173
node --test tests/motion.test.mjs
```

`vercel.json` publishes `site/` with no build step. `platform/` is a separate Next.js experiment, not the live app.

## What a real version would need

Rider accounts and verification, real bikes with lock control and battery telemetry, live location with geofenced parking, payments and refunds, and the operations side: charging, maintenance and rebalancing.

---

Built by [Rahul Khanke](https://portfolio.hulax.uk/) · [GitHub](https://github.com/HuLaxx)
