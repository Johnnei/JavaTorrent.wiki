**BitTorrent Enhancement Proposal #29**

The uTorrent Transport Protocol is designed to allow users to run Torrents in the background without draining their internet connection. The uTP implementation targets to have a certain delay on the packets and throttling down when the delay is too high. Effectively limiting the torrent bandwidth usage to whatever is the free bandwidth

## Torrent Client configuration

This module has a slight different configuration style due to implementation constraints. To expose the needed data for the `ConnectionDegradation` the `UtpModule` instance needs to be available as local variable. Example:

    UtpModule utpModule = new UtpModule();
    TorrentClient torrentClient = new TorrentClient.Builder()
            // Your usual configuration
            .registerModule(utpModule)
            .setConnectionDegradation(new ConnectionDegradation.Builder()
                    .registerDefaultConnectionType(utpModule.getUtpSocketClass(), utpModule.createSocketFactory(), Optional.empty())
                    .build())
            .build();