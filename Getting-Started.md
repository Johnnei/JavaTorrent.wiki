JavaTorrent has two major components which cooperate to get you your files.
The `TorrentClient` is the container and manager of the configuration and regulates the handling of `Torrent` instances.

To start downloading one need to first create an instance of `TorrentClient` using the `TorrentClient.Builder`. With this class the user will be presented with plenty of options of which many are mandatory (Future versions may introduce defaults).

## Torrent Client Configuration
These are all the options currently available to tweak the TorrentClient instance with.
### Mandatory
These options are mandatory to decide on and the `TorrentClient` will fail to build when they aren't supplied.
#### Connection Degradation
The connection degradation system provides the order in which connection types should be used. The torrent client will attempt to connect with the default connection type first and then 'degrade' to less prefered protocols if the connection can't be established. The core implementation only supplies a TCP implementation.
##### Example
    new TorrentClient.Builder()
        .setConnectionDegradation(new ConnectionDegradation.Builder()
            .registerDefaultConnectionType(TcpSocket.class, TcpSocket::new, Optional.empty())
            .build())

##### Related Modules
* [[BEP 29|uTP]]: Adds support for uTP connections.

#### Executor Service
A lot of the tasks the TorrentClient performs are being done on a thread-pool. All tasks which cause blocking operation (and thus may cause thread-exhaustion from the pool) spawn a dedicated thread. So this pool is advised to run which a fixed count of threads. The more threads the less congestion there will be on the threads. The core implementation uses several scheduled tasks per Torrent, but other modules might scale differently with tasks.

##### Example
    new TorrentClient.Builder()
        .setExecutorService(Executors.newScheduledThreadPool(2))

#### Peer Connector
The Peer Connector is used to establish connections with peers (Commonly the result of an announce on a tracker). The core implementation provides two types of Connectors: `PeerConnector` and `PeerConnectorPool`. The peer connector is a connector which connects to a single peer at a time. The peer connector pool is a connector which connects to multiple peers at a time by using multiple `PeerConnector` instances.

##### Example
    new TorrentClient.Builder()
        .setPeerConnector(PeerConnector::new)

#### Peer Distributor
The peer distributor is used to allow to limit the amount of connected peers and how they will be distributed to all the torrents. The core implementation provided two types of distributors: `EqualDistributor` which attempts to equally divide all the peers, and `UncappedDistributor` which does not impose a limit.

##### Example
    new TorrentClient.Builder()
        .setPeerDistributor(UncappedDistributor::new)

#### Tracker Protocols
To discover peers which are downloading a torrent the 'Tracker' system is being used. Trackers have several protocols defined to interact with them. The UDP variant is highly popular as it's a more efficient implementation for the tracker-side. The core implementation currently does not provide a tracker protocol (HTTP which is defined by the core is planned for 0.6.0). Use [[BEP 15|UDP Trackers]] to interact with UDP trackers.

##### Example
**Note**: This shows the example for UDP trackers.

    new TorrentClient.Builder()
        .registerModule(new UdpTrackerModule.Builder()
            .setPort(Config.getConfig().getInt(8661))
            .build())

#### Phase Regulator
The phase regulator is used to configure which phases each torrent goes through. The core implementation provides `PhaseData` (Which downloads the torrents) and `PhaseSeed` which uploads the torrent.

##### Example
    new TorrentClient.Builder()
        .setPhaseRegulator(new PhaseRegulator.Builder()
            .registerInitialPhase(PhaseData.class, PhaseData::new, Optional.of(PhaseSeed.class))
            .registerPhase(PhaseSeed.class, PhaseSeed::new, Optional.empty())
            .build())

##### Related Modules
* [[BEP 9|Metadata]]: The ut_metadata extension adds two phases to add support for magnet link based downloads.

### Optional
#### Download Port
To initiate a two way connection and to interact with trackers the port at which we are listening. When not set we will announce that we're listening on port '0' which will commonly result in invalid tracker states and should be avoided.
##### Example
    new TorrentClient.Builder()
        .setDownloadPort(6881)

#### Accept Incoming Connections
To allow external peers to initiate a connection with us we must be actively listening for connections. This is disabled by default. To enable it add `acceptIncomingConnections(true)` to the builder. This should be used in combination with [Download Port](#download-port).