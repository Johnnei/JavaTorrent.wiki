**BitTorrent Enhancement Proposal #9**

Extension name: ut_metadata

This extension introduces the concept of 'magnet links' and a way to download the torrent files. These links contain minimal information in order to join the peer swarm and to initiate the torrent. Upon starting a torrent based on the magnet link the client first connects to several peers waiting for someone to include the metadata size during the handshake. Once we know the size we can start downloading the blocks which make up the torrent file. Once the torrent file is completed we can verify it by the hash of metadata file. When the hash matches we can continue the download as if it was started by a torrent file.