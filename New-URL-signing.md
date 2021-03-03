# New URL validation (Draft -- do not use yet)
This is a  revision to the older [[Urlvalidation]] page, updating the security of hashed URL validation at Tizra. This validation technique is also used in some Tizra SSO implementations, and we will be moving to this URL validation hash technique over time.

The Signed URLs can be time-limited for safety, and cannot be tampered with to change their function. Attendees arrive at the Tizra-hosted content with already logged in with appropriate access rights.

The technical idea is to have a basic cross-server handshake that enables, but does not require
a round-trip handshake, with all information passed in the URL itself. Tizra's server and the
remote server share a secret key used for security. First, a description of the format and functionality of the URLs.

Tizra Sites accept URLs of the forms
```
http://<server name>/<path>?<parameters>&validation_key2=<key>
http://<server name>/<path>?validation_key2=<key>
```

In most applications, the Tizra URLs using this validation technique will be part of a custom authentication setup, and they will follow one of these patterns:
```
http://<server name>/authcallback/_/internal?<parameters>&validation_key2=<key>
http://<server name>/authcallback/_/remoteAuthenticationAgent?<parameters>&validation_key2=<key>
```
## URL contents

URLs should be Tizra `https` URLs, using the custom site name configured for a site, or one of the Tizra-managed `.tizrapublisher.com` urls (_e.g._ `s10001-test.tizrapublisher.com`, `s2001-preview.tizrapublisher.com`, `mysite.tizrapublisher.com`, etc.).

### General rules

URLs (and any other strings used in this process) are case-sensitive, and should be represented in UTF-8 encoding before conversion to byte sequences. Tizra treats all URLs as UTF-8. Tizra does not currently apply any Unicode normalization rules to the strings. Failure to use UTF-8 can cause validation problems if user's names or other information in a validated URL include accented letters or non-roman scripts.

### URL Parameters
The validation_key2 parameter is used to secure the URL, and validate its source. The basic scheme is that an authentication code
is created by hashing the URL with a secure hash function `HMAC-SHA-256`, and a secret key which is shared between Tizra and a remote system. This hash is attached to the URL, and the receiver of the URL can repeat the calculation and check that the result matches the supplied verification key. It must be the last (or only) URL query parameter specified.

Normal URL escaping rules should be applied to values and keys in the query strings. We parse the URLs after interpreting escape sequences. Due to browser behaviors designed to help resolve technically incorrect links, some unescaped special characters may come through correctly, but this is not recommended. 

The following parameters are used:

`validation_key2`

* **(required)** The base64-encoded result of the HMAC calculation performed as specified below.

`timecode`

* **(optional)** If time-limited URLs are required, this parameter will specify a time code. Details are given below. Tizra's default time code validation supports a moderately long lifetime, to limit the effects of clock skew, and to account for the fact that URLs may sit in the browser for some time before a user activates them.

`nonce` or `state`

* `optional` either of these parameters can be used to increase the security of URLs by including single-use random information on a URL to improve the security of the validation process. When state is used in a URL that is part of a protocol exchange it should be preserved (as the issuing system is tracking private data associated with the random value), and may need to be propagated from other sources. If nonce data is present the receiving system should make sure that the nonce is not re-used. In practice a random UUID is a good nonce, or state key with a low chance of collision.

## Calculation of validation codes

URLs are protected by a shared secret between a Tizra site and the referring site. This secret is required to create a correct URL, and is used to validate the source of an incoming request. The validation code is a cryptographic hash of, the content of the URL, and a secret key. If a timecode is present, or a state value is supplied, they must be valid at the time of use of the URL by the receiving system.

### Time base

In order to keep synchronization and time zones from being a problem, we need an
absolute time code with low resolution; we start with the Unix standard time: _milliseconds elapsed since January 1, 1970, 00:00:00 GMT._

This is not affected by daylight savings, and should be obtained by the proper system call, not calculation from local system time. In cases of operating systems with a different starting date for their clocks, the time in milliseconds can be adjusted after the GMT time is obtained. Homegrown "conversions" to GMT from local time have been the biggest cause of validation problems for Tizra customers, with problems occurring in spring and fall when "daylight savings" time changes occur. These actually happen on different dates in different locations.

We then round this to a lower accuracy, so that validation is easy, and the URL is good for a reasonable period of time. Take the Unix time in milliseconds should be divided by 1800000 (30 minutes) and the result truncated give an integer. The time code  is the digits of that calculation in base 10, with no leading zeros. Characters should be encoded in UTF-8.

### Calculating the validation key

The validation key should be calculated by applying the HMAC-SHA-256 algorithm to the URL, and base64 encoding the result. The resulting base64-encoded string is URL-safe and can be added as a new validation_key2 parameter to the url. If the base64 result were 
`https://sorenpoulsen.com/calculate-hmac-sha256-with-java`
```
http://amonline.trb.com/authcallback/10u3t4/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=http://amonline.trb.org/&u_FirstName=Joe&u_LastName=RandomUser&validation_key=75bd9486e54d36b7045513697e6080de
```
The URL must be represented in UTF-8. (Default for Java, but apparently not for ASP.)

There's a nice HMAC example in java [[here|https://sorenpoulsen.com/calculate-hmac-sha256-with-java]] which I've modified in the sample code below.

The Tizra system will validate that the URL was correct by removing the
validation_key and calculating the same code on the rest of the URL
combined with the current time code, and the shared secret.

If the URL is expired the time codes will be different and the digest will not match and the
validation will fail. if any of the parameters have been tampered with, the digest will not
match and the validation will fail.

The validation check is actually with a small window in the time code
(+/-1). This compensates for any clock skew or rollover during the calculation, as well as offering the user some time to use the URL before it expires. If validation fails that means that the URL
is too stale, the time calculations are in error, or the URL has been tampered with. In that case, the user will be presented with a Tizra login failure page, and will have a chance to log in again.

If you wish the website to delegate all authentication to your servers, we need an https URL and sample login form, and we can deliver credentials to your server, and you can redirect to the site if they are in order. This last is a convenience to keep all login data in one place, but is not a requirement.

The following Java class is one we use in testing the URLS:

```

import com.cubchicken.common.util.CryptUtils;

/**
 * 4995edcd5ed2dbc2d17e1c532068506e, 3694f7878ea9bc9262eaa0b4d0c564cc, cacef4a1fe723057c9b07da77acff3b1
 */

/**
 * command line tool to test remote URLs by generating validation strings.
 * 
 * @author dgd
 * 
 */
public class DateCode {

	/**
	 *
	 */
	private static final long TIME_VALIDITY_PERIOD = 1800000L;

	public static void main(String[] args) {
		if (args.length < 2) {
			System.err.println("usage: DateCode <secret> <url> <time>? ");
			System.exit(2);
		}
		java.util.Date now = new java.util.Date();
		long time = now.getTime();
		String key = args[0];
		String UrlToHash = args[1];
		if (args.length > 2) {
			time = Integer.parseInt(args[2]);
		}
		calculateCode(time, key, UrlToHash);
		calculateCode(time * TIME_VALIDITY_PERIOD, key, UrlToHash);
	}

	/**
	 * @param time
	 * @param key
	 * @param UrlToHash
	 */
	protected static void calculateCode(long time, String key, String UrlToHash) {
		System.out.println("raw time was: " + time);
		System.out.println("truncated time was: " + Long.toString(time / TIME_VALIDITY_PERIOD));
		System.out.println();
		String hashme = key + UrlToHash + time / TIME_VALIDITY_PERIOD;
		String md5Hex = CryptUtils.md5Hex(hashme);
		System.out.println("\n----------\n");
		System.out.println("Hashing string: " + hashme);
		System.out.println("hash: " + md5Hex);
		System.out.println();
		System.out.println(UrlToHash + "&validation_key=" + md5Hex);
		hashme = key + UrlToHash + ((time / TIME_VALIDITY_PERIOD) - 1);
		md5Hex = CryptUtils.md5Hex(hashme);
		System.out.println("\n----------\n");
		System.out.println("Hashing string: " + hashme);
		System.out.println("hash: " + md5Hex);
		System.out.println("hash: " + md5Hex);
		System.out.println(UrlToHash + "&validation_key=" + CryptUtils.md5Hex(hashme));
		hashme = key + UrlToHash + ((time / TIME_VALIDITY_PERIOD) + 1);
		md5Hex = CryptUtils.md5Hex(hashme);
		System.out.println("\n----------\n");
		System.out.println("Hashing string: " + hashme);
		System.out.println("hash: " + md5Hex);
		System.out.println();
		System.out.println(UrlToHash + "&validation_key=" + CryptUtils.md5Hex(hashme));
	}
}
```