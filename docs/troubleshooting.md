# Troubleshooting

## Logging in to a legacy iDRAC over SSH

Old iDRAC firmware only offers SSH algorithms that current OpenSSH clients disable, and the connection fails with errors such as `no matching host key type found` or `no matching MAC found`. Enable the old algorithms for that host only, for example in `~/.ssh/config`:

```
Host idrac-legacy
  HostName idrac1.example.org
  User root
  HostKeyAlgorithms +ssh-rsa
  KexAlgorithms +diffie-hellman-group14-sha1
  MACs +hmac-sha1
  Ciphers +aes128-cbc
```

Then run `ssh idrac-legacy`. This combination worked on an iDRAC 7; other firmware versions may need different algorithms. It re-enables weak algorithms, so do not apply it to other hosts.

## Stale Virtual Console session

On an iDRAC 7, a Virtual Console session left open by a client that was closed abruptly stayed active for many hours. The next start showed "A session to this device already exists" and the container kept restarting: the container stops whenever the Java client exits, and `restart: always` starts it again.

Log in over SSH (see above), list the sessions and close the stale one:

```
racadm getssninfo
racadm closessn -i <SSNID>
```

Pick the session of type `Virtual Console`; the IP address column shows where it came from. Avoid `racadm closessn -a`: it closes every session, including other administrators and your own SSH session.

While troubleshooting, set `restart: "no"` on the service to stop the restart loop, which opens a new session on every attempt. Then start the container again.

## Certificate dialog on iDRAC 7

At start the client may ask "The connection to <host> is untrusted. Do you want to run the application?", with a reason such as "Certificate has expired". The default certificate of the iDRAC 7 tested here is self-signed and expired, and its owner does not match the address used to connect, so the client cannot trust it. Click **Run** to continue. If nobody answers, the dialog times out, the client closes and the container stops (and starts again when `restart: always` is set). See [Legacy iDRAC](legacy-idrac.md#certificate) for what a certificate change can and cannot fix.

## Virtual Media on iDRAC 7

The iDRAC 7 client needs the native library from `avctVMAPI_DLLLinux64.jar`, which the container downloads when the iDRAC serves it. Older versions of this container did not download it and showed "The Virtual Media native library failed to load". That message no longer appears, but the console menu bar of the iDRAC 7 tested here has no Virtual Media entry (the iDRAC 6 tested has one). Virtual Media has not been verified on iDRAC 7.
