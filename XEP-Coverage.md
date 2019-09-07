## Overview

DJabberd targets to be a Perl Toolkit for XMPP, from which you can build a solution, including communication server. As such majority of XEPs are implemented as external plugins. If some XEP is supported natively that's ususally done either as a show-case (limited functionality, should be extended by plugins) or as being necessary for normal functionality (eg. compatibility layer unlikely to be implemented as plugin).

## List of supported XEPs

Implemented either in core or in external plugins


XEP | Namespaces | Description | Status
----|------------|-------------|--------
[XEP-0004](http://xmpp.org/extensions/xep-0004.html) | `jabber:x:data` | Data Forms - Complex data exchange | Parsing/Representation implemented in Core (0.86+ DJabberd::Form)
[XEP-0016](http://xmpp.org/extensions/xep-0016.html) | `jabber:iq:privacy` | Privacy Lists - Personal XMPP Firewall in server | Implemented in [DJabberd::Plugin::Privacy](https://github.com/rufferson/DJabberd-Plugin-Privacy)
[XEP-0030](http://xmpp.org/extensions/xep-0030.html) | `http://jabber.org/protocol/caps` | Service Discovery - Capability information retrieval | Implemented in Core (DJabberd::IQ), extendable via IQ hook - each plugin injects own identity/feature and handles its processing.
[XEP-0045](http://xmpp.org/extensions/xep-0045.html) | `http://jabber.org/protocol/muc` | MUC - Multi User Chat | Implemented in [DJabberd::MUC](https://github.com/rufferson/DJabberd-MUC)
[XEP-0048](http://xmpp.org/extensions/xep-0048.html) | `storage:bookmarks` | Bookmarks - MUC rooms bookmarks | Supported by XEP-0049 implementation (Private XML Storage), Supported by XEP-0163 (PEP) persistent-node implementation
[XEP-0049](http://xmpp.org/extensions/xep-0049.html) | ` jabber:iq:private` | Private XML Storage - generic user storage | Implemented in [DJabberd::Plugin::PrivateStorage](https://github.com/gitpan/DJabberd-Plugin-PrivateStorage)
[XEP-0054](http://xmpp.org/extensions/xep-0054.html) | `vcard-temp` | vCard-temp - vCard XML over IQ | Implemented in DJabberd::Plugin::VCard ([DJabberd-VCard](https://github.com/rufferson/DJabberd-VCard)) and similar
[XEP-0077](http://xmpp.org/extensions/xep-0077.html) | `jabber:iq:register` | Inband Registration - Create account right from client | Implemented in Core (DJabberd::IQ), extendable via RegisterJID/UnregisterJID hook chains.
[XEP-0078](http://xmpp.org/extensions/xep-0078.html) | `` | IQ Authentication (Obsolete) - Non-SASL Authentication (compat) | Implemented in Core (DJabberd::IQ), extendable via GetPassword/CheckDigest/CheckCleartext hook chains.
[XEP-0090](http://xmpp.org/extensions/xep-0090.html) | `` | Entity Time (Obsolete) - discover entity's localtime | Implemented in DJabberd::Plugin::EntityTime ([DJabberd-EntityTime](https://github.com/gitpan/DJabberd-EntityTime))
[XEP-0114](http://xmpp.org/extensions/xep-0114.html) | `` | Jabber Component Protocol - Extend XMPP Server with external extensions | Implemented in Core (DJabberd::Component::External, DJabberd::Connection::ComponentIn/Out)
[XEP-0115](http://xmpp.org/extensions/xep-0115.html) | `` | Entity Capabilities - improve service discovery by hashing static features | Implemented in Core (v0.86+ DJabberd::Caps), although server optimisation is not implemented, only digest generation and validation, as well as advertises own capabilities in stream features.
[XEP-0126](http://xmpp.org/extensions/xep-0126.html) | `` | Invisibility - hide own presence | Implemented as part of [DJabberd::Plugin::Privacy](https://github.com/rufferson/DJabberd-Plugin-Privacy) together with XEP-0186
[XEP-0160](http://xmpp.org/extensions/xep-0160.html) | `` | Offline Messages - store messages while offline | Implemented in [DJabberd::Delivery::OfflineStorage](https://github.com/rufferson/DJabberd-Delivery-OfflineStorage) (v0.05+)
[XEP-0163](http://xmpp.org/extensions/xep-0163.html) | `` | Personal Eventing Protocol (PEP) | Implemented in [DJabberd::Plugin::PEP](https://github.com/rufferson/DJabberd-Plugin-PEP) - partial implementation, no official XEP-0060 implementation hence only presence-based subscription and no (PEP-)node configuration.
[XEP-0170](http://xmpp.org/extensions/xep-0170.html) | `` | Recommended Order of Feature Negotiation | Implemented in Core - Connection will add tls first, then anything else in specified by plugins order. SASL/Auth are ignored if tls is mandatory. 
[XEP-0178](http://xmpp.org/extensions/xep-0178.html) | `` | SASL External - best practices for TLS Certificate authentication | Implemented in Core (v0.86+ in DJabberd::SASL::Connection::External, DJabberd::SASL::AuthenSASL, DJabberd::Stanza::SASL) 
[XEP-0186](http://xmpp.org/extensions/xep-0186.html) | `` | Invisible Command (Deferred) - simplified XEP-0126 | Implemented in [DJabberd::Plugin::Privacy](https://github.com/rufferson/DJabberd-Plugin-Privacy)
[XEP-0191](http://xmpp.org/extensions/xep-0191.html) | `` | Blocking Command - simplified XEP-0016 | Implemented in [DJabberd::Plugin::Privacy](https://github.com/rufferson/DJabberd-Plugin-Privacy)
[XEP-0198](http://xmpp.org/extensions/xep-0198.html) | `` | Stream Management - Controllable and resumeable connection | Implemented in [DJabberd::Plugin::SMX](https://github.com/rufferson/DJabberd-Plugin-SMX)
[XEP-0199](http://xmpp.org/extensions/xep-0199.html) | `` | Ping - Connection and server availability check | Implemented in [DJabberd::Plugin::Ping](https://github.com/gitpan/DJabberd-Plugin-Ping)
[XEP-0202](http://xmpp.org/extensions/xep-0202.html) | `` | Entity Time - discover entity localtime | Implemented in DJabberd::Plugin::EntityTime ([DJabberd-EntityTime](https://github.com/gitpan/DJabberd-EntityTime))
[XEP-0203](http://xmpp.org/extensions/xep-0203.html) | `` | Delayed Delivery - handle non-real-time delivery | Implemented in [DJabberd::Delivery::OfflineStorage](https://github.com/rufferson/DJabberd-Delivery-OfflineStorage) as reusable <delay/> tag injection call
[XEP-0220](http://xmpp.org/extensions/xep-0220.html) | `` | Server Dialback - DNS based S2S Authentication | Implemented in Core (DJabberd::DialbackParams, DJabberd::Stanza::DialbackResult/Verify, DJabberd::Connection::ServerIn/Out, etc.)
[XEP-0237](http://xmpp.org/extensions/xep-0237.html) | `` | Roster Versioning - Send Roster delta if client cached it | Implemented in Core (0.86+: DJabberd::Roster, DJabberd::RosterItem, DJabberd::RosterStorage, DJabberd::IQ). Storage plugin must support record versions to enable it.
[XEP-0280](http://xmpp.org/extensions/xep-0280.html) | `` | Message Carbons - relay conversation to all connected resources | Implemented in [DJabberd::Plugin::Carbons](https://github.com/rufferson/DJabberd-Plugin-Carbons)
[XEP-0288](http://xmpp.org/extensions/xep-0288.html) | `` | Bidirectional Server Connection - use single TCP/TLS connection for S2S | Implemented in [DJabberd::Connection::ServerBiDi](https://github.com/rufferson/DJabberd-Connection-S2SBiDi) extension
[XEP-0313](http://xmpp.org/extensions/xep-0313.html) | `` | Message Archive Management | Implemented as in-memory-only buffer in [DJabberd::Plugin::MAM](https://github.com/rufferson/DJabberd-Plugin-MAM) but extendable to support persistent storage
[XEP-0352](http://xmpp.org/extensions/xep-0352.html) | `` | Client State Indication (Deferred) - Allow server to optimize delivery | Implemented in [DJabberd::Plugin::SMX](https://github.com/rufferson/DJabberd-Plugin-SMX) together with [google:queue[(https://mail.jabber.org/pipermail/summit/2010-February/000528.html) equivalent support 
[XEP-0357](http://xmpp.org/extensions/xep-0357.html) | `` | Push Notifications (for mobile platforms) | Implemented in [DJabberd::Plugin::Push](https://github.com/rufferson/DJabberd-Plugin-Push) plugin as server-only implementation plugin - needs actual ''App Server'' to push to mobile OS push servers
[XEP-0359](http://xmpp.org/extensions/xep-0359.html) | `` | Unique and Stable Stanza IDs | Implemented as part of [DJabberd::Plugin::MAM](https://github.com/rufferson/DJabberd-Plugin-MAM) to handle origin-id element
[XEP-0363](http://xmpp.org/extensions/xep-0363.html) | `` | HTTP File Upload | Implemented in [DJabberd::Component::HTTPUpload](https://github.com/rufferson/DJabberd-Plugin-HTTPUpload) for both component service and FCGI web-app
[XEP-0368](http://xmpp.org/extensions/xep-0368.html) | `N/A` | SRV records for XMPP over TLS | Implemented in the Core (0.86+) as external SSL facilitated (offloaded) TLS. SSL Offload engine needs to tackle SNI/ALPN, DJabberd will demux the stream based on stream headers/attributes.