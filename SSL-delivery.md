### SSL Delivery (https: URLs)

Tizra can configure your site to use secure (encrypted) delivery of content via the `https` protocol. This keeps data private during transmission to the user's browser, and verifies the identity of your site with an external authority (a registrar).

Tizra offers two options for SSL delivery. 

+ If you just want a secure, registered domain, we can turn on SSL delivery for the site name in your Site Settings, and Tizra will provide a sub-domain of tizrapublisher.com to you. *e.g.* `joes-books.tizrapublisher.com`. At some point, secure delivery of all `tizrapublisher.com` URLs may become a standard tizra feature.
+ If you want your own domain name, you must find a registrar and get a secure server certificate created. Most registrars offer different levels of validation and price for a certificate; all will require you to prove that you control the domain name in question; higher-priced certificates do more verification, contacting with an official representative of your organization by telephone, checking corporate registrations, etc. Browsers now recognize and flag the higher levels of validation with a distinctive interface (usually a green address in the address bar).

If you are happy with a `tizrapublisher.com` domain, make sure that you like the site name in your admin settings, and tell us that you want to enable SSL delivery, and you're done.

The process of getting your own certificate for a custom domain can be confusing, but the validation process involves your organization. Most IT departments do this, and there are often policies in place about how it is best done. They should probably be your first stop.

Here's a quick cheat sheet of how SSL certificates work, and then a cheat sheet of how to give us what we need:

1. The certificate itself is public, and is delivered to any user who tries to connect to the secure server.
1. Requests for certificates are (cryptographically) signed with a secret key (that you make) that must also be available on the server.
1. There are many different kinds of cryptography that can be used in the certificate process; your registrar (or IT department) will tell you what to do; if they don't provide advice we currently use RSA keys of 2048 (or more) bits, with SHA-2 hashing on the certificates.
1. The browser attempting to make the connection can check that the server has the secret key for the certificate before believing the information in the certificate.
1. The certificate is also signed by the registrar that issued your certificate. Most registrars have a hierarchy of secret keys, each more tightly guarded than the next, with the most-secret key not accessible to any networked computer. This means that more than one certificate may be needed by a browser to verify the identity of a site. Extra certificates would come from your registrar and are called "intermediate certificates".
1. Certificates and keys can be stored in a variety of formats, but PEM, DER, and PKCS12 the ones you are likely to encounter. You generally have a choice about what format you get, but procedure vary. PEM is a text-based format, which tends to associated with the APACHE server, and Unix, while the DER format is binary, and is more common on Windows.

Here's how to get the information to us:

1. *You should use a newly-created secret key for your Tizra Certificate**. For security reasons, you don't want to share secret keys between servers, as, if stolen, it can be used by another server to pretend to be your site (green bar and all). Secret keys are easy to create, so there's no reason to use the same one with more than one hosting organization.
1. **We need PEM encoded certificates and keys**. If you can't get them in the right format, we can help you convert them.
1.  **We need any intermediate certificates.** When you get your certificate, will probably also get one or more "intermediate certificates" from the registrar. These let the client validate the registrar's identity without exposing too much information, and allow the registrar to revoke certificates in the event of a breach. Some registrars provide this as a separate download. If we have the wrong intermediate certificate (even from the right registrar), we can't install things. In some cases this is not required because the registrar has registered their intermediate certificates with browser vendors in advance.
1. **Stick all of this stuff into one file.** *Order doesn't matter,* but we suggest Intermediate certificates first, then your secure certificate, then the private key. That makes it easier to manage given that certificates don't have anything in them that a human can read without help.
1. **Use secure FTP (sftp), to deliver the file to us.** This is the best way because you don't want your secret key to be sent over the network unencrypted, as it would be if you email it to us.

Tizra will then validate the certificate information, install it, and enable secure delivery for your site.

The file you send us should look something like this:

````
—–BEGIN CERTIFICATE—– 
MIIB0TCCATqgAwIBAgIQUq+2SdEkLr5K6xqjSEvRsDANBgkqhkiG9w0BAQUFADAU

   .. more gibberish ..
Y2nd44bYEpmaBy7XJ5UIGEkuD3VIxT2S+2bCwkRR+9/+7vggR2q7l7YEktM2mFBI
yqOMOroAw+5cdc06c/B7UimwKFczsyhi9LUIr3rXI42FdXBHWw== 
—–END CERTIFICATE—–
—–BEGIN CERTIFICATE—– 
MAsGA1UdDwQEAwIEsDATBgNVHSUEDDAKBggrBgEFBQcDATANBgkqhkiG9w0BAQUF

   .. more gibberish ..
Y2nd44bYEpmaBy7XJ5UIGEkuD3VIxT2S+2bCwkRR+9/+7vggR2==
—–END CERTIFICATE—–
—–BEGIN RSA PRIVATE KEY—– 
MIICXQIBAAKBgQDedH/Kb8d0oqAu2+huQTHhQbqP1gx2Ae6LOtVejTt1Tg54f/iF 

   .. more gibberish ..
gFlJxAuPc2ckMXsegTJf+mMaoS59KXMqcNh3B8P4V2ko 
—–END RSA PRIVATE KEY—–
````
### Finally

Remember, if you or your IT staff need help, we can assist with some or all of these steps on an hourly basis.


