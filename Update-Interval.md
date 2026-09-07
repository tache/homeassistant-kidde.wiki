> ⚠️ **UNDER DEVELOPMENT** — This page documents the options flow added for
> [#135](https://github.com/tache/homeassistant-kidde/issues/135), which is not
> in a published release yet. The steps below apply to v0.2.2 and later. On
> v0.2.1 and earlier there is no "Configure" button; see
> [Older installs](#older-installs) at the bottom.

# Update Interval

The update interval controls how often the integration polls the Kidde HomeSafe
cloud API for new device data.

- **Default**: 30 seconds
- **Minimum**: 5 seconds
- **Recommended**: 30–60 seconds for most setups

## Changing it

1. Go to **Settings → Devices & Services**
2. Find **Kidde HomeSafe** and click **Configure**
3. Adjust **Update Interval (seconds)** and submit

The integration reloads automatically and the new interval applies immediately.
Your devices, entities, and history are preserved — this is not a re-setup.

Values below 5 seconds are rejected with "Invalid update interval, must be >= 5
seconds." and the form stays open.

## Choosing a value

**Polling talks to Kidde's cloud, not to your detectors.** The integration calls
`api.homesafe.kidde.com`; it does not contact the alarms directly. A shorter
interval therefore does **not** drain your detectors' batteries. What it does
affect:

- **Home Assistant CPU** — every poll parses a full device payload
- **API call volume** — a 5-second interval is six times the requests of a
  30-second one
- **Rate limiting** — Kidde publishes no documented limit, and none has been
  observed in practice, but a very aggressive interval is untested territory

Kidde's own devices report on their own schedule, so polling faster than the
devices update gains you nothing. If you are chasing faster alarm response,
note that this is a polling integration — it is not a substitute for the
audible alarm or Kidde's own notifications.

## What happens during a change

Saving a new interval triggers a config entry reload: the integration unloads
and sets itself up again with the new value. Briefly, entities may show as
`unavailable` while that happens — this is normal and resolves on the first
refresh, usually within a second or two.

Automations that trigger on `unavailable` states may fire during this window.
That is worth knowing if you have alerting built on entity availability.

## Configure vs Reconfigure

These are two different things and are easy to confuse:

| Button | What it does |
|---|---|
| **Configure** | Adjusts the update interval only. Never touches credentials. |
| **Reconfigure** | Appears when authentication fails. Re-enter your email and password. |

If your credentials stop working, Home Assistant surfaces a re-authentication
prompt on the integration itself. Clicking **Configure** will not fix an
authentication problem.

## Older installs

On v0.2.1 and earlier there is no options flow, so the interval is fixed at
whatever was set during initial setup. Changing it required deleting the
integration and adding it again — which meant re-entering credentials and
losing entity history and customizations.

If you are on an older version, upgrade rather than deleting and re-adding.
After upgrading, your existing interval is preserved and the **Configure**
button becomes available.

## How it works internally

For anyone reading the code: the interval chosen at setup is stored in the
config entry's `data`. Edits from the options flow are written to the entry's
`options` instead, and `async_setup_entry` reads `options` first with `data` as
the fallback. That means existing installs need no migration, and the
re-authentication flow — which copies the original `data` value forward —
continues to work unchanged.
