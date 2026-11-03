# Sync

Sync keeps watched status, resume points and the watchlist the same on your Kodi devices at home: say a
PC and a TV. There's no server and no account: each paired device sends the others what changed.

- **Every device is equal.** Each keeps the whole history, so any of them can be switched off for a while,
  or removed for good, and the others carry on.
- **Any number of devices.** A change passes from device to device, so devices that were never paired with
  each other still get it, as long as they're linked through others.
- **Fast.** A change reaches the paired devices within seconds when they're on, and every 5 minutes
  otherwise; a device that was off catches up when it's back.

Sync needs Tally 0.1.11 or later on every device, and the devices on the same home network.

## Pairing two devices

1. On both devices, turn on **Tally → Settings → Sync → Sync with other devices**.
2. On one device, choose **Pair a device → Show a code on this device**. It shows a 6-digit code and its
   address for 2 minutes.
3. On the other, choose **Pair a device → Enter another device's code**, pick the first device from the list
   and type the code.

The first sync sends each device's whole history to the other. Both say **Paired with …**.

If the first device isn't listed (some TVs don't answer the search), choose **Enter an address** and type
the address shown with its code.

To add a third device, pair it with any of the others. Pairing it with two of them means that losing either
one doesn't cut it off.

## Paired devices

**Settings → Sync → Paired devices** lists the devices this one syncs with and when each last synced, with
an error if the last try failed. Choose one to:

- **Sync now** with it.
- **Remove** it. It can't sync with this device again until it's paired again. It keeps what it already
  has, and is told it was removed if it can be reached. A removed device shows *Not paired any more*.

A device you won't use again is best removed from the others' lists.

## What syncs

| Synced | Not synced |
| --- | --- |
| Plays (watched movies and episodes) | Settings, players and the TMDb key |
| Mark as unwatched, Forget this title | TMDb's data (each device fetches its own) |
| Resume points, and their removal | Import history logs |
| The watchlist, adding and removing | |

Next Up, shows' progress and statuses follow from the plays, so they match too. A show a device has only
heard of through sync is looked up on TMDb within a minute or two.

### When devices disagree

- **Plays add up:** a watch on any device counts. The same watch recorded on two devices before they
  were paired (the same history imported on both) counts once, if they're within a minute of each other.
- **The latest wins** for resume points, the watchlist and removals. What a device does after it received
  another's change always counts as later, even if their clocks differ.
- **A removal only removes what came before it.** Mark as unwatched on the TV doesn't undo a watch on the
  PC made after it; Forget this title keeps what was watched on another device after it was forgotten.

## Troubleshooting

- **The other device isn't listed:** make sure Sync is on there, then use **Enter an address**.
- **Windows asks about the firewall:** allow Kodi on private networks. Sync uses TCP port 52401 and UDP
  port 52402.
- **A device shows an error in Paired devices:** it's off or unreachable; it syncs when it's back. If its
  address changed, Tally finds it again on the network.
- **Another app uses port 52401:** change **Port** (Expert settings level) on that device; the others find it
  on its new port.

## Security

Sync works on your home network only (devices outside it would need port forwarding, which isn't
supported). Pairing gives the two devices a long random key that every request carries; a device without
one is refused. Like Kodi's own web server, Sync uses plain HTTP, so the traffic isn't encrypted on your
network.
