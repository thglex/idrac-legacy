# Legacy iDRAC: TLS, firmware and certificates

This page is for people who still run Dell servers with an iDRAC 6 or 7 and want to reach them and leave them as safe as possible. The container in this repository only opens the console. Most of what makes a legacy iDRAC hard to use, and unsafe, lives in the iDRAC itself.

## Check what your iDRAC offers

```
nmap -Pn -p 443 --script ssl-enum-ciphers <idrac-host>
nmap -Pn -p 443 --script ssl-cert <idrac-host>
```

The first command lists the protocol versions the web interface accepts (`SSLv3`, `TLSv1.0`, `TLSv1.1`, `TLSv1.2`). The second shows the certificate: subject, issuer, key size, signature algorithm and validity dates.

In a set of seven iDRACs (iDRAC 6 and 7), six offered TLS 1.2, and one iDRAC 7 on firmware 1.57.57 offered only SSLv3 and TLS 1.0. To read the firmware version, log in over SSH (see [Troubleshooting](troubleshooting.md)) and run `racadm getversion`.

## Browsers refuse TLS 1.0

Current browsers will not talk to an iDRAC that only offers TLS 1.0. Firefox shows `SSL_ERROR_UNSUPPORTED_VERSION`. The certificate is not the cause: two iDRAC 7 with the same factory certificate behaved differently, because only one of them offered TLS 1.2. The TLS versions come from the firmware.

The console container is not affected, since it runs Java without security restrictions. To open the web interface of such an iDRAC while it cannot be updated, use the [web proxy](web-proxy.md).

## Update the firmware

The proper fix is a firmware update:

* The [release notes of iDRAC 7 and 8 firmware 2.40.40.40](https://dl.dell.com/topicspdf/idrac7-8-lifecycle-controller-v2404040_Release-Notes_en-us.pdf) describe a selectable TLS protocol: 1.0 and higher, 1.1 and higher, or 1.2 only.
* A [Dell community answer](https://www.dell.com/community/en/conversations/systems-management-general/tls-version-for-firmware-16665/6707e96f460d77355f99438d) to the same browser error recommends updating an iDRAC 7 on the 1.x series to 1.66.65 first, the last 1.x version, before moving to 2.x. This is community advice, not an official procedure.
* Download the packages for your model from the Dell support site and read the release notes of every version you install, including what they say about the update path.
* Plan a maintenance window and check in the release notes what is restarted during the update.

Once the firmware offers the option, restrict the web interface to TLS 1.2 only. Check the menu and the setting name for your version in Dell's documentation.

## Certificate

Many legacy iDRACs ship with a default certificate that comes with the firmware, is the same on every unit and has expired. Two iDRAC 7 on firmware 1.x showed the same `iDRAC7 default certificate`, valid from 2011 to 2021. Other units showed certificates named after the service tag of the server, valid for ten years.

`racadm sslcertview -t 1` shows the server certificate. On an iDRAC 7 with firmware 1.57.57 the `racadm` available over SSH can generate a certificate signing request (`sslcsrgen -g`, with `-s` for the status), but it has no option to download the request, no command to upload a certificate, and `sslcertdelete` accepts only type 3, a custom signing certificate. The server certificate cannot be replaced over SSH on that firmware. Use the web interface (it can generate the request and upload the signed certificate) or Dell's remote RACADM, see the guides below. Neither was tested for this page.

What a new certificate changes:

* It removes the expired certificate warnings.
* It does not change the TLS versions: that needs a firmware update.
* The console client asks "Do you want to run the application?" whenever it cannot trust the certificate: expired, unknown issuer or a name different from the address used to connect. Whether a certificate from your own certificate authority removes that dialog has not been tested.

`racadm sslresetcfg` resets the web certificate to the default and restarts the web server. On firmware that ships the default certificate, that probably brings the same certificate back (not tested).

## Checklist

* Change the factory credentials: the default of iDRAC 6 and 7 is `root` with `calvin`.
* Keep the iDRAC on a management network, never on a user network or the internet.
* Update the firmware, then restrict the web interface to TLS 1.2 only.
* Replace the default certificate with one from your certificate authority.
* Use the proxy only while an old firmware is unavoidable: it brings TLS 1.0 back on one hop of your network.

## References

* [RACADM CLI Guide for iDRAC 8/7 version 2.40.40.40](https://dl.dell.com/topicspdf/idrac7-8-lifecycle-controller-v2404040_reference-guide_en-us.pdf). Guides for other versions are listed at [dell.com/idracmanuals](https://dell.com/idracmanuals).
* [Release notes of iDRAC 7 and 8 firmware 2.40.40.40](https://dl.dell.com/topicspdf/idrac7-8-lifecycle-controller-v2404040_Release-Notes_en-us.pdf)
