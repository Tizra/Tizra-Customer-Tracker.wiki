# Encrypted login URLs

These URLs are used to forward login information to the Tizra server. Any user-specific information needed for access control can be forwarded, and the Tizra access control and e-commerce facilities can use the forwarded information to control access or determine pricing and offer eligibility. The Encrypted URLs are time-limited for safety, and cannot be tampered with to change their function. Attendees arrive at the Tizra-hosted content with already logged in with appropriate access rights.

The technical idea is to have a basic cross-server handshake that enables remote login, but does not require
a round-trip handshake. All needed information is passed in the URL itself. Tizra's server and the
remote server share a secret key used for security. First, a description of the format and functionality of the URLs.

Tizra Sites accept URLs of the form
```
http://<server name>/authcallback/sso/internal?<user-information-parameters>&time=<time>&salt=<randomstring>&validation_key2=<key>
```
## URL rules

URLs are case-sensitive, _except that we normalize email addresses to
*lowercase*_ within the Tizra system.

### URL Parameters
The `validation_key2` parameter is used to secure the URL, and validate its source. It should be the last
parameter specified, and is generated dynamically as described below.

The following parameters are available for a login:

_account_email_ **required**
*  the email-address of the user. This will automatically become a Tizra account
under which the user will be granted access to the Tizra-hosted content. (This account will be
used for tracking and access control-purposes, not for authentication). This parameter must be
present. To register a login failure (so that we can handle the login process consistently) use
a blank account_email value with a regular encrypted return.


_time_ **required**
* the normalized UTC time at the server as described below.

_salt_ **optional but recommended**
This string, if present is an anti-forgery measure. It should be a random string (we recommend a random UUID as it is any easy way to get some random globally-unique data. This string prevents certain attacks on URL validation, and cannot be repeated in interactions with the Tizra server, as long as the time code in the URL is valid.

_group_ids_ **optional, but almost always used**
*  a semicolon-separated list of privilege classes to be applied to this account or
session. The access rights will be configured at the Tizra end using our normal access control
and will determine pricing eligibility, and/or access privileges to any content hosted at Tizra.
Any list of values are fine for this parameter, which frequently is a list of product identifiers.

_target_ **optional**
* a URL-encoded URL path on the tizra site that should be accessed after login by the user.
If this is omitted, the user will go to the site home page. By a URL path, we mean that the protocol and site name should not be included in the url, just the parts of the URL following the host name.

* *u_name* fields **optional**
* Tizra accounts can have _user information fields_ (metadata) associated with them if desired. These are useful for customer names, addresses, membership numbers,
user groups, etc. Based on the definition at the Tizra site, this information may be public and revisable by the user, or hidden and for use in managing the site. The fields are configured at any time from the normal Tizra site management interfaces. This protocol allows any such fields to be updated whenever a user logs in.  `u_` will update a one of these fields.

So `u_firstName` specified in a URL would set the `firstName` field on the user account that is being logged in. User fields are always optional. They are case sensitive. If a any field including group_ids is not present in the URL, its value, if any, in the Tizra system, is not changed.

For instance:
```
http://example.tizrapublisher.com/authcallback/sso/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=/&u_FirstName=Joe&u_LastName=RandomUser&time=3234234&salt=235b550e-b977-11eb-b685-170f3b2e2dce&validation_key2=LgwqM0D1CNdRCnuPVEFbV0/uTNLM+4scOY3wUgM71ng=
```

Assuming that the `example.tizrapublisher.com` site exists, and that the site-id is correct, and that the validation_key2 is correct, this would:

1. Create the joe@foo.com account if it does not already exist.

2. Update the group_ids for that account (adminTags at the Tizra end)

3. Update user properties: `FirstName` and `LastName`

4. redirect the user's browser to the page: http://example.tizrapublisher.com/

## Calculation of validation codes

URLs are protected by a shared secret between a Tizra site and the referring site. This secret is required to create a correct URL, and is used to validate the source of an incoming request. The validation code is a cryptographic hash of the time, the content of the URL, and a secret key, so all must match for a URL to be valid.

### Time base

In order to keep synchronization and time zones from being a problem, we need an
absolute time code with low resolution; we start with the Unix standard time, _milliseconds elapsed since January 1, 1970, 00:00:00 UTC._

This is not affected by daylight savings, and should be obtained by the proper system call, not calculation from local system time. In cases of non-Unix operating systems with a different starting date, the time in milliseconds can be adjusted after the GMT time is obtained, if an appropriate library call is available.

We then round this to a lower accuracy, so that validation is
easy, and the URL is good for a reasonable period of time. Take the Unix time, divide by 1800000 (30 minutes) and truncate the result to an integer. The time code we will use in encryption is the digits of that calculation in base 10, with no leading zeros. Characters should be encoded in Unicode. The code will be valid for the 1/2 hour time period before and the time period after this calculated time. This protects us against _clock skew_, possible differences in time setting at the different systems.

### Calculating the validation key

The complete login URL is first constructed:
```
http://example.tizrapublisher.com/authcallback/sso/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=/&u_FirstName=Joe&u_LastName=RandomUser&time=3234234&salt=235b550e-b977-11eb-b685-170f3b2e2dce
```

An SHA-256 digest of the entire resulting string is
calculated, and that digest is converted to base64 encoding and appended to the URL as the value of
the validation_key2, giving the result . I'm using "SecretPassword" as the shared key in the examples here:

```
http://example.tizrapublisher.com/authcallback/sso/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=/&u_FirstName=Joe&u_LastName=RandomUser&time=3234234&salt=235b550e-b977-11eb-b685-170f3b2e2dce&validation_key2=yUoadfYPKmYq7k27PWJ8YOIP7Pg6r+GNrb/SlcAsp48=
```

The URL must be represented in UTF-8 in your system, in order for the validation_key2 calculation to be correct.

The Tizra system will validate that the URL was correct by 
1. removing the
validation_key2 and calculating the same code on the rest of the URL, 

2. checking the time code provided for validity.

3. Making sure that the salt has not been previously used.

If the salt is not a repeat and the time is valid, but were tampered with any any way, the validation key will be different,
validation key will not match, and the
validation will fail.

The validation check actually covers a a longer period than the base calculation (the current time code calculated at Tizra is valid as long as it matches exactly, or is one more or less than the code in the URL. This prevents failures if the two server clocks are not perfectly synchronized, as well as offering the user some additional time to use the URL before it expires. If validation fails that means that the URL
is too stale, the time calculations are in error, or the URL has been tampered with. In that case, the user will be be offered a chance to log in again.

If you wish the website to delegate all authentication to your servers, we need an https URL and sample login form, and we can deliver credentials to your server, and you can redirect to the site if they are in order. 

Java example code for calculating an appropriate HMAC and URL. This  code can be run from the command line so that you can check your calculations of the validation_key, and as a complete example of how the calculation should be done:
```
import java.io.UnsupportedEncodingException;
import java.math.BigInteger;
import javax.crypto.Mac;
import javax.crypto.spec.SecretKeySpec;
import java.util.Base64;
import java.util.Date;

public class TestSigning {
  private static final long TIME_VALIDITY_PERIOD = 1800000L;
  public static void main(String[] args) {
    try {
        System.out.println("Current time code: " + new Date().getTime()/TIME_VALIDITY_PERIOD);
      byte[] secret = args[0].getBytes("UTF-8");
      String url = args[1];
      byte[] hmacSha256 = calcHmacSha256(secret, url.getBytes("UTF-8"));
      System.out.println("Encoded Url:");
      System.out.println("    "+url  + "&validation_key2=" + Base64.getEncoder().encodeToString(hmacSha256));
      hmacSha256 = calcHmacSha256(secret, url.getBytes("UTF-8"));
    } catch (UnsupportedEncodingException e) {
      e.printStackTrace();
    }
  }
  static public byte[] calcHmacSha256(byte[] secretKey, byte[] message) {
    byte[] hmacSha256 = null;
    try {
      Mac mac = Mac.getInstance("HmacSHA256");
      SecretKeySpec secretKeySpec = new SecretKeySpec(secretKey, "HmacSHA256");
      mac.init(secretKeySpec);
      hmacSha256 = mac.doFinal(message);
    } catch (Exception e) {
      throw new RuntimeException("Failed to calculate hmac-sha256", e);
    }
    return hmacSha256;
  }
}
```

A sample run on as Unix system looks like this:
```
Prompt> java TestSigning SecretPassword 'http://example.tizrapublisher.com/authcallback/sso/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=/&u_FirstName=Joe&u_LastName=RandomUser&time=3234234&salt=235b550e-b977-11eb-b685-170f3b2e2dce'
Current time code: 900846
Encoded Url:
    http://example.tizrapublisher.com/authcallback/sso/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=/&u_FirstName=Joe&u_LastName=RandomUser&time=3234234&salt=235b550e-b977-11eb-b685-170f3b2e2dce&validation_key2=yUoadfYPKmYq7k27PWJ8YOIP7Pg6r+GNrb/SlcAsp48=
```
