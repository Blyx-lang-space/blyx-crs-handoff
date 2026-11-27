# Crs Handoff

![Kea](https://github.com/Rahulchaube1/blyx-crs-handoff/raw/v0.1.2/editor/icon.png)

Require the expected coordinate-system identifier before allowing a vector-layer merge.

Maps, environment and scientific acquisition · framework · 0.1.2

Framework bird: Kea.

## Drive the workflow

Start with `crs_handoff_start()`. For each event call `crs_handoff_step(snapshot, event, value)`, persist the returned snapshot, and dispatch `crs_handoff_command(snapshot)` to your application’s adapter. The host owns I/O, event ordering, duplicate detection and durable command delivery. A matching event produces one command. Rejected events retain the phase and saved quantity. An invalid snapshot yields an empty vector.

The snapshot contains phase ID, saved quantity and last command ID. Event values are whole numbers from zero through one billion. In the table, **x** is the event value and **r** is the saved quantity. Rules match in listed order. To validate a whole history without running effects use `crs_handoff_replay(events, values)`. It returns the final snapshot or an empty vector on rejection.

| Current phase | Event | Guard | Next phase | Command | New quantity |
|---|---|---|---|---|---|
| idle | expect | x>0 | checking | record_target_crs | x |
| checking | layer | x=r | ready | accept_alignment | r |
| checking | layer | x!=r | reproject | transform_layer | r |
| reproject | transformed | x=r | ready | accept_alignment | r |
| ready | merge | always | done | merge_layer | r |

Phase IDs in order from zero: idle, checking, ready, reproject, done.

## Replay your own events

After installing the demo, run the following from its directory. Supply alternating event names and integer values. The command prints each requested action and exits with status 1 at the first rejected transition, or 2 for malformed arguments.

```sh
blyxc native-run main.blyx -- expect 4326 layer 3857 transformed 4326 merge 0
```

## Run this checkout

Run `blyxc native-run main.blyx` to reproduce `expected.txt`. Run `blyxc native-run checks.blyx` and compare the complete output with `checks-expected.txt`.

## Try the published project

```sh
nest demo crs_handoff@0.1.2
blyxc native-run crs_handoff-demo/main.blyx
```

Install with `nest add crs_handoff@0.1.2` and import `vendor::crs_handoff::crs_handoff`.

Maintained by Rahul Chaube. [Blyx](https://www.blyx-lang.space) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Sponsor](https://github.com/sponsors/Rahulchaube1)


## Editor snippets

Use this extension with the Blyx Language extension. In a .blyx file, type one of the following prefixes and invoke editor completion.

- `crs_handoff_start`
- `crs_handoff_step`
- `crs_handoff_command`
- `crs_handoff_replay`
- `use_crs_handoff`
