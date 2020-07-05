## High Level Overview

SASL Mechanisms are configured at
```
<DJabberd::SASL::AuthenSASL>
  Mechanisms blah blah ...
</DJabberd::SASL::AuthenSASL>
```
however enabling mechanism does not automatically enable its implementation. Moreover something needs to implement credentials management (CheckCleartext / GetPassword hooks).

When client is familiarized with advertised mechanisms and chooses one it responds back with `<auth>` nonza.
Those  with `'urn:ietf:params:xml:ns:xmpp-sasl'` namespace are handled then by DJabberd::Stanza::SASL class.
Specifically it handles `<auth/>`, `<response/>` and `</abort>` messages.
These are responded usually by `<challenge/>`, `<success/>` and `<failure/>` messages:
```
S <                                         <stream>  < C
S > <stream>                                          > C
S > <features><mechanisms>...</mechanisms></features> > C
S <                    <auth mechanism='x'>...</auth> < C
S > <challenge>...</challenge>                        > C Optional, multi
S <        <response or abort>...</response or abort> < C Optional, multi
S > <success or failure>...</success or failure>      > C
S <                                           <abort> < C Optional
```
See [RFC 6120 Section 6](https://tools.ietf.org/html/rfc6120#section-6) for wire format details.

While doing so Stanza::SASL handlers are calling for SASL::Manager via GetSASLManager hook and asking manager if it supports requested mechanism first.

Default SASL Manager is built on top of [Authen::SASL](https://metacpan.org/pod/Authen::SASL) perl module and is then creates DJabberd::SASL::Connection::AuthenSASL instance which is wrapping Authen::SASL object.
The Authen::SASL object is created with callbacks connected to hooks CheckCleartext and GetPassword. Those hooks could be populated by any Authen::* Plugin.

Finally DJabberd::Stanza::SASL::handle_auth is making server_start call on the Authen::SASL wrapper which based on chosen method generates (and DJabberd::Stanza::SASL sends) success/failure or challenge 

Current implementation of the Authen::SASL [supports only](https://metacpan.org/source/GBARR/Authen-SASL-2.16/lib/Authen/SASL/Perl) EXTERNAL, PLAIN, LOGIN, CRAM_MD5, DIGEST_MD5, GSSAPI and ANONYMOUS methods. To support additional mechanisms DJabberd::SASL::AuthenSASL injects additional implementations (mechanisms) into Authen::SASL::Perl:: namespace for it to be able to create necessary mechanism instances.

## Low Level Details

DJabberd::SASL::AuthenSASL - Implements DJabberd::Plugin that glues all pieces together
 - Config_mechanisms(sets advertised mechanisms)
 - Registers HandleStanza(DJabberd::Stanza::SASL)
 - Registers GetSASLManager(DJabberd::SASL::Manager::AuthenSASL)
 - Registers SendFeatures(configured mechanisms)
 - Registers CheckCert(EXTERNAL fingerprint verification)

DJabberd::Stanza::SASL - Implements DJabberd::Stanza to handle wire format for SASL
 - On `<auth>` for mech EXTERNAL
   - Handles ext_auth
 - On `<auth>`
   - Calls GetSASLManager to obtain current DJabberd::SASL::Manager implementation
   - Checks Manager has proposed mech configured as supported
   - Calls ::Manager::server_new to retrieve SASL Server wrapped into DJabberd::SASL::Connection::AuthenSASL and sets it as DJabberd::Connection::sasl property
   - Calls conn->sasl->server_start with decoded `<auth>` payload, passing callback ::send_reply which sends back `<challenge>`, `<success>` or `<failure>`
 - On `<response>`
   - Calls conn->sasl->server_step after sanity checks, passes ::send_reply cb which sends back `<success>` or `<failure>`
 - On `<abort>`
   - Sends back `<failure><aborted/></failure>`

DJabberd::SASL::Manager::AuthenSASL - Implements DJabberd::SASL::Manager that brokers SASL Server implementations wrapping it into DJabberd::SASL::Connection interface
 - Holds reference to DJabberd::SASL plugin to respond to is_mechanism_supported call
 - Creates Authen::SASL instance with callbacks connected to Hooks CheckCleartext and GetPassword, the instance is wrapped in DJabberd:SASL::Connection by ::server_new call

DJabberd::SASL::Connection::AuthenSASL - Implements DJabberd::SASL::Connection interface which holds Authen::SASL instance and authenticated identity
 - Simple wrapper which merely uses AUTOLOAD to call Authen::SASL methods.
