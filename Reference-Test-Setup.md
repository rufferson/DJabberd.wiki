<a href='https://xmpp.net/result.php?domain=ruff.mobi&amp;type=server'><img src='https://xmpp.net/badge.php?domain=ruff.mobi' alt='xmpp.net score' /></a>  <a href='https://compliance.conversations.im/server/im.ruff.mobi'><img src='https://compliance.conversations.im/badge/im.ruff.mobi'></a> 

## Intro

Reference test setup is used for development, and is based on ArchLinux container running djabberd service. Existing reference container has IPv6 only public IP therefore the observatory reference above is given for prod server which uses identical front-end configuration.

## Platform Setup

Platform setup is mostly about preparing the system - installing and configuring prerequisites. The core prerequisites (required by the main package):

- Async Event Engine: `pacman -Su perl-danga-socket`
- Log and Debug: `pacman -Su perl-log-log4perl`
- XML Parser: `pacman -Su perl-xml-libxml`
- JID normalisation: `pacman -Su perl-unicode-stringprep`
- TLS Encryption / Crypto EVP: `pacman -Su perl-net-ssleay`
- Resolvers: `pacman -Su perl-net-dns`
- IPv6 support: `pacman -Su perl-io-socket-inet6`
- SASL Handler: `pacman -Su perl-authen-sasl`

And additional prerequisites (required by essential plugins):
- Persistent Data Storage: `pacman -Su perl-dbd-sqlite`
- XML Private Storage: `pacman -Su perl-uri perl-file-slurp`
- HTTP Upload: `pacman -Su perl-fcgi perl-cgi-fast nginx`

Create unprivileged account and sandbox:
```
# useradd -d /srv/xmpp -G http -s /bin/nologin xmpp
# mkdir /srv/xmpp
# chown xmpp:xmpp /srv/xmpp
# chmod 770 /srv/xmpp
```

Setup NGINX, obtain LE certificates - that differs greatly from person to person preferences so will just describe what needs to be done:
- Setup (user writable) .well-known directory where ACME agent will be able to put necessary challenge.
- Setup HTTPS server using LE certificates.
- (Optional) Setup NGINX-based TLS Offload (stream reverse-proxy) for XEP-0368. You can use so-called LegacySSL as well for that.
- Setup FCGI endpoint for XMPP Upload, here I'll put more details later in plugin configuration as it involves plugin specifics.

Now clone necessary modules and plugins:
```
git clone git@github.com:rufferson/DJabberd.git
git clone git@github.com:rufferson/DJabberd-Component-HTTPUpload.git
git clone git@github.com:rufferson/DJabberd-Connection-S2SBiDi.git
git clone git@github.com:rufferson/DJabberd-Delivery-OfflineStorage.git
git clone git@github.com:rufferson/DJabberd-Plugin-Carbons.git
git clone git@github.com:rufferson/DJabberd-Plugin-MAM.git
git clone git@github.com:rufferson/DJabberd-Plugin-PEP.git
git clone git@github.com:rufferson/DJabberd-Plugin-Ping.git
git clone git@github.com:rufferson/DJabberd-Plugin-Privacy.git
git clone git@github.com:rufferson/djabberd-privatestorage.git
git clone git@github.com:rufferson/DJabberd-Plugin-Push.git
git clone git@github.com:rufferson/DJabberd-Plugin-SMX.git
git clone git@github.com:rufferson/DJabberd-RosterStorage-SQLite.git
git clone git@github.com:rufferson/DJabberd-VCard.git
git clone git@github.com:rufferson/DJabberd-Authen-SQLite.git
git clone git@github.com:rufferson/DJabberd-Component-S5P.git
git clone git@github.com:rufferson/DJabberd-Plugin-XDisco.git
```
You'll also need `DJabberd-EntityTime-0.03` which you can get from [CPAN](https://metacpan.org/pod/DJabberd::Plugin::EntityTime) and last one - Authen::SQLite you can grab there as well if I still didn't push my repo (minor tweaks - configurable registration).

Now you'd need to step into each cloned repo and execute there `perl Makefile.PL prefix=/usr/local && make test && sudo make install`. You can change `/usr/local` to any other directory, just don't forget to update then PATHes (you'll need to do it before actually to pass tests):
```
sudo vim /etc/profile.d/perl-local.sh
export PATH=/usr/local/bin/site_perl:$PATH
export PERL5LIB=/usr/local/share/perl5/site_perl
:wq
```
Now would need to configure djabberd service and logger:
```
mkdir /etc/djabberd
vim /etc/djabberd/log.conf
log4perl.logger.DJabberd = DEBUG, screen
log4perl.logger.DJabberd.Hook = INFO

log4perl.logger.DJabberd.Connection.XML = INFO

log4perl.appender.screen = Log::Log4perl::Appender::ScreenColoredLevels
log4perl.appender.screen.layout = Log::Log4perl::Layout::PatternLayout
log4perl.appender.screen.layout.ConversionPattern = %P %-5p %-40c %m %n
log4perl.appender.screen.Threshold = WARN
:wq
```
This sets conservative logging on the console but you can always extend it with environment variables if required. Conservative logging allows using it with systemd managed service without flooding the journal. And finally configure service itself. Note below certificate references are pointing to the place you install certificates for NGINX, so may need to adjust it. The dhparams technically is not required for TLS1.3 as it uses pre-set groups, but we'll generate it nevertheless if you'd like to use TLS1.1 at some point. 
```
vim /etc/djabberd/djabberd.conf
SSLCertificateFile /etc/ssl/certs/cert.pem
SSLCertificateKeyFile /srv/xmpp/cert.key
SSLCertificateChainFile /etc/ssl/certs/full.pem
SSLCACertificateFile /etc/ssl/cert.pem
SSLCACertificatePath /etc/ssl/certs
# One of TLSv1 TLSv1.1 TLSv1.2 TLSv1.3
SSLMinProtocol TLSv1.2

# More strength less compat
SSLCipherSuite DHE:ECDHE:SHA2:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!SHA:!PSK:!RC4:!ARIA
# Middleground - some compat, high strength
#SSLCipherSuite DHE:ECDHE:SHA2:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4:!ARIA:!DSS:!SEED:!SSLv3:!AES128:!CAMELLIA128
# Bastion - no compat, high strength
#SSLCipherSuite DHE:ECDHE:SHA2:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!SHA:!PSK:!RC4:!ARIA:!AES128:CAMELLIA128

SSLECDHCurve secp384r1
SSLDHparamFile /etc/ssl/dhparam.pem

PidFile /srv/xmpp/daemon.pid

SSLPort /tmp/_djabberd.sock g+http

S2SServerTransport DJabberd::Connection::ServerBiDi
S2SClientTransport DJabberd::Connection::ServerBiDi
ClientSSLTransport DJabberd::Connection::ClientIn

<VHost im.ruff.mobi>
        RequireSSL y
        S2S y
        RequireSSLS2S y
        <Plugin DJabberd::SASL::AuthenSASL>
                Optional n
                Mechanisms EXTERNAL SCRAM-SHA-1 SCRAM-SHA-1-PLUS SCRAM-SHA-512 SCRAM-SHA-512-PLUS
        </Plugin>

        <Plugin DJabberd::Authen::SQLite>
                Database         authen.sqlite
                DBTable          authen
                DBUsernameColumn username
                DBPasswordColumn password
        </Plugin>

        <Plugin DJabberd::RosterStorage::SQLite>
                Database roster.sqlite
        </Plugin>

        <Plugin DJabberd::Plugin::VCard::PEP/>
        <Plugin DJabberd::Plugin::PrivateStorage::SpoolDirectory>
                Directory /srv/xmpp/private_storage
        </Plugin>

        <Plugin DJabberd::Plugin::SMX>
                Resume  300
                CSI     soft
                smcsi   true
        </Plugin>

        <Plugin DJabberd::Plugin::MAM::InMemoryOnly>
                default roster
        </Plugin>

        ChildService upload.im.ruff.mobi HTTP Server
        <Plugin DJabberd::Component::HTTPUpload>
                host upload
                url https://im.ruff.mobi/xmpp/upload
                dbfile http-upload.sqlite
        </Plugin>

        ChildService s5p.im.ruff.mobi SOCKS5 Proxy
        <Plugin DJabberd::Component::S5P>
                Host    s5p
                Port    5280
                ExtIP   im.ruff.mobi
        </Plugin>

        <Plugin DJabberd::Plugin::XDisco>
                ServiceURI stun:im.ruff.mobi:3478?transport=udp
                ServiceURI turn:im.ruff.mobi:3478?transport=udp
                ServiceURI turns:im.ruff.mobi:8443?transport=tcp
                ServiceCreds stc:im.ruff.mobi?hmac=sha1&psk=DJabberWocky
        </Plugin>
        <Plugin DJabberd::Plugin::PEP::Spool />
        <Plugin DJabberd::Plugin::Carbons />
        <Plugin DJabberd::Plugin::Push />

        <Plugin DJabberd::Plugin::EntityTime />
        <Plugin DJabberd::Plugin::Ping />

        <Plugin DJabberd::Delivery::Local />
        <Plugin DJabberd::Delivery::S2S />
        <Plugin DJabberd::Delivery::OfflineStorage::SQLite>
                Database offline.sqlite
                Types Message
        </Plugin>
        <Plugin DJabberd::Plugin::Privacy::InMemoryOnly />
</VHost>
```
SSL-Offload port (nginx fronting) is configured as `/tmp/_djabberd.sock` with group override to `http`. You may need to adjust it to match your nginx group and also make sure the djabberd user (eg `xmpp`) is member of that group - so that user can do chgrp call. Or you may simply run djabberd under the same user as http server and remove `g+http` part whatsoever.
The fronting configuration is as simple as this:
```
stream {
    server {
        listen               5223 ssl;
        listen          [::]:5223 ssl;
        proxy_pass           unix:/tmp/_djabberd.sock;
        ssl_certificate      /etc/ssl/certs/ec.full.pem;
        ssl_certificate_key  /etc/ssl/private/ec.cert.key;

        ssl_session_cache    shared:TLS:60m;
        ssl_session_timeout  30m;

        ssl_protocols TLSv1.2 TLSv1.3;

        ssl_ciphers "DHE:ECDHE:SHA2:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4:!ARIA:!DSS:!SEED:!SSLv3";
        ssl_prefer_server_ciphers on;
        ssl_dhparam /etc/ssl/dhparam.pem;
    }
}
```
All SQLite databases will be created in home directory (/srv/xmpp). For HTTP Upload additional NGINX configuration needs to be applied - to setup upload FCGI handler at location /xmpp/upload:
```
        location /xmpp/upload {
            add_header Content-Security-Policy "default-src 'none'; frame-ancestors 'none'";
            add_header Access-Control-Allow-Origin "*";
            add_header Access-Control-Allow-Methods "OPTIONS, HEAD, GET, PUT";
            add_header Access-Control-Allow-Headers "Cookie, Content-Type";
            fastcgi_split_path_info ^/xmpp/upload/([^/]+)/([^?/]+)$;
            fastcgi_param PATH_INFO $fastcgi_path_info;
            fastcgi_param X_DB_FILE         /srv/xmpp/http-upload.sqlite;
            fastcgi_param X_DATA_DIR        /srv/xmpp/uploads;
            fastcgi_param X_SLOT_TIME       60;
            fastcgi_pass unix:/tmp/xmpp-upload.sock;
            include fastcgi_params;
        }
```
Here you can see several configuration-sepcific elements:
- Regex `fastcgi_split_path_info` is doing extraction of script_name and path_info into capture groups. script_name is used to extract unique token and path_info to extract file name.
- Variable `X_DB_FILE` tells FCGI where to find SQLite database where xmpp server component will be allocating upload slots.
- Variable `X_DATA_DIR` tells where to put actual uploaded files (under unique tokens, to avoid conflicts).
- Variable `X_SLOT_TIME` specifies the lifetime of the upload slot, after the expiration slot cannot be used for upload, only for download (if upload happened with upload window time).
- The `fastcgi_pass` directive refers to pre-set default path of the communication socket created by the FCGI process (passed as FCGI_SOCKET_PATH).

The actual FCGI service then could be configured as systemd service unit like this
```
[Unit]
Description=FastCGI XMPP HTTPUpload Service
After=nss-user-lookup.target

[Service]
Environment=FCGI_SOCKET_PATH=/tmp/xmpp-upload.sock
UMask=0007
ExecStartPre=/usr/bin/rm -f $FCGI_SOCKET_PATH
ExecStart=/usr/bin/perl -wT  /usr/local/share/perl5/site_perl/DJabberd/Component/HTTPUpload.pl
Restart=always
User=xmpp
Group=http

[Install]
WantedBy=multi-user.target
```
Here `FCGI_SOCKET_PATH` environment should match to nginx directive above. Also the path to HTTPUpload.pl FastCGI script should be adjusted to point to actual install location. ExecStartPre command is used to ensure socket is cleaned prior to start as otherwise FCGI library fails to create it and thus start the service.