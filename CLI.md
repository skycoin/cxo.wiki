`/cmd/cxocli`
=============

The cxocli is command-line interface for a CXO node. The cli is admin tool.

### Flags

Command-line flas are:

- `-a` - RPC address, defaults to `[::]:8997`
- `-e` - execute given command and exit
- `-h` - show help about command-line flags

### Commands

- `add feed <public key>` - start sharing given feed
- `del feed <public key>` - stop sharing given feed
- `subscribe <address> <pub key>` - subscribe to feed of a connected peer
- `unsubscribe <address> <public key>` - unsubscribe from feed of a connected
  peer
- `connect <address>` - connect to node with given address
- `disconnect <address>` - disconnect from given address
- `connections` - list all connections, in the list
  - direction
    -  "-->" means that this connection is incoming
    -  "<--" means that this connection is outgoing
  - status
    - (✓) means that connection is established
    - (⌛) means that this connection is establishing
- `incoming connections` - list all incoming connections
- `outgoing connections` - list all outgoing connections
- `connection <address>` - list feeds of given connection
- `feed <public key>` - list connections of given feed
- `feeds` - list all feeds
- `roots <public key>` - print brief information about all root objects of
  given feed
- `tree <pub key> [seq]` - print root by public key and seq number, if the seq
  omitted then last full root printed
- `info` - get brief information about node
- `listening address` - print listening address
- `stat [public key] [seq query]`
  show detailed statistic; optional public key shows statistic
  of a feed (instead of all feeds), and optional seq query
  shows statistic of range of root objects; the stat can be used
  this ways:
  
  - `stat`
    statistic of all, by default it shows statistic of every feed
    and last root of every feed
  - `stat full`
    statistic of all, output can be big
  - `stat 022241cd1857ec73b7741ccb5d5494743e1ef7075ec71d6eca59979fd6be58758c`
    statistic of given feed
  
  the _seq query_ can be used if public key given, there are variants:
   - `1`    - statistic of given root (with seq = 1)
   - `1..3` - statistic of root objects 1, 2 and 3
   - `..3`  - statistic of all root obejcts before 3 (inclusive)
   - `3..`  - statistic of all root obejcts after 3 (inclusive)
   - `-3`   - statistic of latest 3 root obejcts
   - `+3`   - statistic of first 3 root obejcts
  
    for example
  
    `stat 022241cd1857ec73b7741ccb5d5494743e1ef7075ec71d6eca59979fd6be58758c 1..3`
- `terminate` - terminate node if allowed. See [node.Config.RemoteClose](https://godoc.org/github.com/skycoin/cxo/node#Config.RemoteClose).
- `help` - show help message
- `quit` and `exit` - leave the cli

### History

The cxocli saves history into `.cxocli.history` path at home root.
