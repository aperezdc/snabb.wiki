This page contains an overview of the components that are part of SnabbWall with links to their source files, explaining how they fit together. The target audience are people interesting in hacking on the code, or wanting to have a bird's eye view on the technical details of the project without getting into too much details.

## Components

- `ljndpi` (source: [lib/ljndpi](https://github.com/aperezdc/snabb/tree/snabbwall/lib/ljndpi)) is a binding to the [nDPI](http://www.ntop.org/products/deep-packet-inspection/ndpi/). It lives in [its own repository](/aperezdc/ljndpi) and gets imported into the Snabb tree using [git subtree](https://help.github.com/articles/about-git-subtree-merges/).

- Scanner (`apps.wall.scanner.Scanner`, source: [src/apps/wall/scanner.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/scanner.lua)): Class which implements the bulk of flow identification, and tries to be generic, delegating the final step of analyzing packet payloads to subclases.

   - `apps.wall.scanner.ndpi.NdpiScanner` (source: [src/apps/wall/scanner/ndpi.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/scanner/ndpi.lua)): This is an implementation of `Scanner` which uses nDPI (via `ljdnpi`).

   - No other `Scanner` implementations exist at the moment, though there is nothing that would prevent having more implementations using different backends. :warning:There might be some code lying around which implicitly relies on the behaviour of nDPI:warning:

- Traffic analyzer (`apps.wall.L7Spy`, source: [src/apps/wall/l7spy.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/l7spy.lua)): Snabb application which analyzes traffic using a scanner.

- Firewall (`apps.wall.L7Fw`, source: :question:): TBD.

- Utilities (`apps.wall.util`, source: [src/apps/wall/util.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/util.lua)): Utility code used by different the different components.

  - `ipv4_addr_cmp()` and `ipv6_addr_cmp()` compare IPv4 and IPv6 addresses respectively, using byte-by-byte comparisons (LuaJIT optimizes this just fine).

  - `rd16(pointer)` and `rd32(pointer)` read 16 and 32-bit values respectively from a FFI memory region. No endianness conversions are done. 

  - `SouthAndNorth`: Utility base Snabb application which implements a half-duplex (`south` → `north`, `north` → `south`) or full-duplex (`south` ⟷ `north`) passthrough of packets, optionally allowing subclasses to provide methods `:on_southbound_packet(packet)` and/or `:on_northbound_packet(packet)` to act on each packet passing through. If one of these methods returns `false` the packet *will be not be forwarded*, and the packet will be freed.


### Scanner

`Scanner` objects are responsible of:

- Identifying traffic flows.
- Analyzing the contents of packets to determine which application they belong to.
- Keeping state of identified flows and the detected application for them.

The class is not meant to be instantiated, but as a basis for concrete implementations (like `NdpiScanner`). It provides the `:extract_packet_info(packet)` which can be used to extract fields from the headers of an IPv4 or IPv6 packet typically used to aggregate multiple packets in the same flow (addresses, VLAN tags, etc), and the offset where to find the payload. This is very useful for scanners like `NdpiScanner` which do not implement their own flow classification.

The following methods *must* be implemented by subclasses:

- `:get_flow(packet)`: Given a packet
- `:flows()`: Creates an iterator over all the flows registered by the scanner. The returned value(s) are expected to follow Lua's `for`-based iteration: `for flow in scanner:flows() do ... end` should work.
- `:scan_packet(packet, timestamp)`: Scan the contents of a packet.
- `:protocol_name(protocol_identifier)`:

## CLI Tools