# E-ink Remote pairing page

Spotify sign-in redirect page for the E-ink Remote. Spotify only redirects to
HTTPS addresses, while the remote serves plain HTTP on the local network, so
this static page forwards the sign-in code to `http://<remote-ip>/callback`.
It stores nothing and only forwards to private IPv4 addresses.

Published from `pairing/index.html` in the (private) firmware repo; edit it
there and copy it here.
