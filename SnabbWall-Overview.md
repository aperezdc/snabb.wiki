This page contains an overview of the components that are part of SnabbWall with links to their source files, explaining how they fit together. The target audience are people interesting in hacking on the code, or wanting to have a bird's eye view on the technical details of the project without getting into too much details.

## Components

- `ljndpi` (source: [lib/ljndpi](https://github.com/aperezdc/snabb/tree/snabbwall/lib/ljndpi)) is a binding to the [nDPI](http://www.ntop.org/products/deep-packet-inspection/ndpi/). It lives in [its own repository](/aperezdc/ljndpi) and gets imported into the Snabb tree using [git subtree](https://help.github.com/articles/about-git-subtree-merges/).

- Scanner (`apps.wall.scanner.Scanner`, source: [src/apps/wall/scanner.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/scanner.lua)): Class which implements the bulk of flow identification, and tries to be generic, delegating the final step of analyzing packet payloads to subclases.

   - `apps.wall.scanner.ndpi.NdpiScanner` (source: [src/apps/wall/scanner/ndpi.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/scanner/ndpi.lua)): This is an implementation of `Scanner` which uses nDPI (via `ljdnpi`).

   - No other `Scanner` implementations exist at the moment, though there is nothing that would prevent having more implementations using different backends. (:warning:There might be some code lying around which implicitly relies on the behaviour of nDPI:warning:)

    - `Scanner` instances can be shared by different applications. This allows e.g. to use one with a `L7Spy` for analyzing traffic, and using the very same scanner for matching L7 protocol info in a firewall application.

- Traffic analyzer (`apps.wall.L7Spy`, source: [src/apps/wall/l7spy.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/l7spy.lua)): Snabb application which analyzes traffic using a scanner.

- Firewall (`apps.wall.L7Fw`, source: [src/apps/wall/l7fw.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/l7spy.lua)): Snabb application which acts as a stateful firewall. It shares a `Scanner` with a `L7Spy` instance, which provides the L7 detection, and can act on matched packets rejecting, dropping, or accepting them. Note that the traffic *must* pass through `L7Spy` before `L7Fw` can handle it correctly.

- Utilities (`apps.wall.util`, source: [src/apps/wall/util.lua](https://github.com/aperezdc/snabb/blob/snabbwall/src/apps/wall/util.lua)): Utility code used by different the different components.

## CLI Tools

- `snabb wall spy` (source: [src/program/wall/spy](https://github.com/aperezdc/snabb/tree/snabbwall/src/program/wall/spy)): Runs the L7 analyzer on a PCAP capture, or on live traffic (from raw sockets, and Intel 10G NIC, or an Intel 1G NIC), reporting the found traffic flows and the guessed applications for them. It's also used by the many of the unit tests (source: [src/program/wall/tests](https://github.com/aperezdc/snabb/blob/snabbwall/src/program/wall/tests/)).