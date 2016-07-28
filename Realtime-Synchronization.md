# How SageMathCloud's Realtime Synchronization works

Whenever a user makes a change — for some definition of change — a patch is made and sent from the client to the server. The patch contains the change and when the change was made. This way if the user loses connection in the middle of some changes, patches are applied in very nearly always the correct order.

This is always well defined based on this diff-match-patch [library](https://code.google.com/p/google-diff-match-patch/) even when patches are distributed from various computers with varying connections. That is to say, the final application of all patches is consistent based on timestamps and changes alone.

The core code for realtime sync in SageMathCloud is mainly found in [syncstring.coffee](https://github.com/sagemathinc/smc/blob/master/src/smc-util/syncstring.coffee). It builds on [synctable.coffee](https://github.com/sagemathinc/smc/blob/master/src/smc-util/synctable.coffee), which provides an interface to rethinkdb, which supports writing when offline, syncing later, merging, etc.

[![Analytics](https://ga-beacon.appspot.com/UA-34321400-3/wiki/Realtime-Synchronization.md)](https://github.com/igrigorik/ga-beacon)