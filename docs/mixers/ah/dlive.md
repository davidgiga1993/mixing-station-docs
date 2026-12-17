# dLive

## Limitations

Mixing Station connects to the dLive MixRack (not the surface).
Certain things are only handled by the dLive surface and are therefore
not accessible to the app:

- Scenes are read-only
- No cue lists
- No soft-keys
- No actions

## Follow channel selection

Direct access to the selected channel isn't possible, however you can enable
the `Ch select follow RTA source` option in Mixing Station which
will select the channel in the app that corresponds to the current RTA signal source.
Combined with the RTA Source Config `Follow Sel` this will effectively follow the selected channel on your desk.

![Follow Sel RTA](follow-sel.png)