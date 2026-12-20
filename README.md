# Haulnet servers

The public list of Haulnet servers: official ones run by the Haulnet project and community ones.
Live status: [servers.haulnet.cc](https://servers.haulnet.cc/).

[Haulnet](https://haulnet.cc/) is a mod that lets R.E.P.O. players play without Photon Cloud: on the host's own
PC, on a Haulnet server or on any server by address. The servers listed here appear in the game as one row per city
on the region page, such as *Europe [Moscow]*; Haulnet measures the ping, checks every server of the city and uses one
that answers and runs a compatible version. Nobody needs to reach the host's PC, and a Haulnet server can stand in
any city, close to its players. Like Photon's servers, it relays messages between the players; the game itself runs on
the PC of the player who created the lobby.

Players can [install Haulnet](https://haulnet.cc/docs/install/) through Thunderstore or GitHub Releases.

## Adding a server

This list is for **public** servers. A listed server appears in every player's game as part of a city row and
Haulnet sends other people's games to it, so its operator takes on a duty: keep it online around the clock on a
stable address, keep it updated and answer reports (see [Rules for operators](#rules-for-operators)). A server for
you and your friends does not belong here: share its address, and friends pick it with "+ Server by address". The
difference is explained at [haulnet.cc/docs/server](https://haulnet.cc/docs/server/#private-or-public).

One pull request per server. Your server must run the `haulnet-server` package and be reachable from the
internet over IPv4: UDP 27000–27002 for players and TCP 27080 (the status endpoint) for the mod and for CI.

1. Fork this repository.
2. Find your city in [`data/locations.json`](data/locations.json). If it is missing, add it:
   - `name`: the common English name in plain ASCII (`Saint Petersburg`, `Sao Paulo`);
   - `id`: the name in lowercase with spaces replaced by `-` (`saint-petersburg`);
   - `country`: the ISO 3166-1 alpha-2 code (`RU`); `region`: one of the region ids;
   - keep the list grouped by region (in the order of `regions`) and sorted by `id` inside each region.
3. Pick the number: the smallest number not yet used by a file in `servers/<region>/<city>-*.json`.
4. Create `servers/<region>/<city>-<N>.json`:

   ```json
   {
     "$schema": "../../schema/server.schema.json",
     "city": "moscow",
     "number": 2,
     "host": "msk2.example.org",
     "port": 27000,
     "operator": {
       "name": "Example Team",
       "github": "example-user",
       "contact": "https://example.org/"
     }
   }
   ```

   | Field | Rule |
   |---|---|
   | `city` | city id from `data/locations.json` |
   | `number` | the number from step 3, same as in the file name |
   | `host` | public DNS name in lowercase with an A record, or a public IPv4 address. An IPv6 address is not accepted here: add it as an AAAA record of the same name, next to the A record |
   | `port` | UDP port of the server's NameServer |
   | `status_port` | optional: TCP port of the status endpoint, only if you changed `STATUS_ADDRESS` (default 27080). Never LuxonServer's own web API (5088) |
   | `operator.name` | person or team shown to players, 2–48 characters, no `<` or `>` |
   | `operator.github` | GitHub account that answers reports about the server |
   | `operator.contact` | optional: an `https://` link or a `mailto:` address |

   No other fields are allowed.
5. Open a pull request and fill in the template. CI checks the entry; a maintainer reviews and merges it.

### What CI checks

- the entry and `data/locations.json` match their JSON Schemas;
- the file is `servers/<region of the city>/<city>-<number>.json`, and nothing else is in `servers/`;
- the city exists, its id is derived from its name, and the city list is in order;
- numbers are unique per city, and a new server takes the smallest free number;
- `host` is a valid DNS name or public IPv4 address (no private, loopback, CGNAT, documentation or reserved
  ranges and names, and no IPv6 address), and `host` + `port` is not listed twice;
- DNS names resolve to public addresses, and no two entries point at the same address and port;
- official servers are the Haulnet project's: `operator.github` `haulnet` and a host `<city>-<N>.play.haulnet.cc`
  always go together, so no other entry can use either; servers.haulnet.cc lists official servers apart from
  community ones;
- for every added or changed entry: `GET http://<host>:<status_port>/status` answers within 5 seconds like
  `haulnet-server` does, and its `luxon` version is listed in [`data/compatibility.json`](data/compatibility.json).
  Bring the server up before you open the pull request.

Run the same checks locally (Python 3.10+):

```bash
pip install -r tools/requirements.txt
python tools/registry.py validate --base origin/main --probe
python tools/registry.py build --out site
```

## Rules for operators

- Run the official `haulnet-server` package and keep it updated; the mod does not choose a server
  that runs an unsupported version for its city, and the status page marks it Incompatible.
- Keep the server online around the clock on a stable public address: a machine that runs all the time (a VPS or
  a dedicated server), not a PC that sleeps. The Haulnet server monitor checks every minute and opens an issue
  after an hour offline; outages move the server down in its city; servers that stay unreachable for a week may be
  removed. Open a new pull request when the server is back.
- Do not inspect, record or sell players' game traffic beyond what is needed to run and protect the server.
  No ads, payments or account requirements for players.
- Answer reports about your server through the GitHub account in `operator.github`.
- Update or remove your entry by pull request when the address changes or the server shuts down.

Maintainers may remove any server that breaks these rules or harms players. Report a problem with a server
through an [issue](https://github.com/haulnet/haulnet-servers/issues/new/choose).

Everything in an entry is public, including the operator name and GitHub account.

## Server names

Every server is named `<Region> [<City>] #<N>`, for example `Europe [Moscow] #1` or `Asia [Tokyo] #2`.
Nobody types the name: CI builds it from the entry, so it is always consistent.

- **Region** comes from the city. Regions are fixed: Europe, Asia, North America, South America, Oceania,
  Africa, Middle East. A city belongs to the region of its geography, not of its country
  (Moscow is in Europe, Novosibirsk in Asia).
- **City** is an id from [`data/locations.json`](data/locations.json).
- **N** is the server's number in its city. A new server takes the **smallest number not used** in that
  city: if Moscow has #1 and #3, the next server is #2. Existing servers keep their number.

## Live status

The page `https://servers.haulnet.cc/` also shows whether each server answers, its load, version and uptime.
The data comes from the Haulnet server monitor ([`monitor/`](monitor/)), which asks every listed server's
status endpoint once a minute from Moscow over IPv4 and keeps the results for 90 days:

| URL | Contents |
|---|---|
| `https://monitor.haulnet.cc/v1/status.json` | state (`online`, `offline` after 3 failed checks in a row, `pending`), versions, rooms and players, uptime for 24 hours, 7 and 30 days |
| `https://monitor.haulnet.cc/v1/history/<id>.json` | daily totals of one server for the last 30 days |

The page also draws one bar per day for the last 30 days. When a listed server stays unreachable for an hour,
reports a LuxonServer version the game does not support, or runs an old `haulnet-server` release for a long time
(two weeks; two days when a minor version behind), the monitor opens an issue here that mentions the operator's
`operator.github` account, and closes it when the problem is gone.

The monitor shows whether a server answers from one place; it is not the ping of a player. It never changes
`servers.json`: a server is removed only by a pull request. The mod checks every server itself (ping, status
endpoint) and uses the monitor only to rank servers: through `status_url` in the list it reads each server's uptime
over 24 hours and 7 days and moves less stable servers down. A server the monitor cannot reach still works in the
game when the player's own check reaches it.

## The published list

After every merge to `main`, CI publishes the list to GitHub Pages at `servers.haulnet.cc`:

| URL | Contents |
|---|---|
| `https://servers.haulnet.cc/v1/servers.json` | the list, schema version 1 |
| `https://servers.haulnet.cc/` | the same list as a web page |
| `https://servers.haulnet.cc/schema/servers-v1.schema.json` | JSON Schema of the list |

```json
{
  "schema_version": 1,
  "updated_at": "2026-11-14T12:00:00Z",
  "source_commit": "<40 hex characters>",
  "compatibility": { "luxon": ["v1.6.1"] },
  "status_url": "https://monitor.haulnet.cc/v1/status.json",
  "regions": [{ "id": "europe", "name": "Europe" }],
  "cities": [{ "id": "moscow", "name": "Moscow", "country": "RU", "region": "europe",
               "display_name": "Europe [Moscow]" }],
  "servers": [{
    "id": "europe-moscow-1",
    "display_name": "Europe [Moscow] #1",
    "region": "europe", "city": "moscow", "number": 1,
    "host": "msk1.example.org", "port": 27000, "status_port": 27080,
    "operator": { "name": "Example Team", "github": "example-user", "contact": "https://example.org/" }
  }]
}
```

- `regions` lists every region in display order; `cities` lists only cities that have servers.
- `servers` are ordered by region, city name and number. Use `id` to refer to a server, not `display_name`.
- Live load and version: `GET http://<host>:<status_port>/status` answers the `haulnet-server` status. A server
  whose `luxon` version is not in `compatibility.luxon` does not work with the current game.
- `status_url` (optional) names the live document of the Haulnet server monitor (see "Live status" above).
- Version 1 may gain new optional fields; readers must ignore fields they do not know. A change that would
  break existing readers is published under a new path (`/v2/`) while `/v1/` keeps being updated.

### Your own list

A community can point the mod's `[Servers] RegistryUrl` at its own list in this format. It may be much shorter than
the published list: cities are optional, and a server without a city is shown as a row of its own, named by its
`display_name`. Servers that share a city listed under `cities` are shown as one row, as in the published list.

```json
{
  "schema_version": 1,
  "servers": [
    { "id": "lounge", "display_name": "Semibot Lounge", "host": "play.example.org", "port": 27000, "status_port": 27080 }
  ]
}
```

Only `schema_version` and each server's `host` are required; `port` defaults to 27000 and `status_port` to 27080.
Servers listed in this repository always have a city.

## Disclaimer

Haulnet is an independent fan project. It is not affiliated with or endorsed by semiwork (developers of
R.E.P.O.) or Exit Games GmbH. "R.E.P.O." and "Photon" are trademarks of their respective owners and are used
only to describe compatibility.

## License

[MIT](LICENSE). The list itself is published under the same license.
