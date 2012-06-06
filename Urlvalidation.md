# Encrypted login URLs

These URLs are used to forward login information to the Tizra server. Any user-specific information needed for access control can be forwarded, and the Tizra access control and e-commerce facilities can use the forwarded information to control access or determine pricing and offer eligibility. The Encrypted URLs are time-limited for safety, and cannot be tampered with to change their function. Attendees arrive at the Tizra-hosted content with already logged in with appropriate access rights.

The technical idea is to have a basic cross-server handshake that enables, but does not require
a round-trip handshake, with all information passed in the URL itself. Tizra's server and the
remote server share a secret key used for security. First, a description of the format and functionality of the URLs.

Tizra Sites accept URLs of the form
```
http://<server name>/authcallback/<site-id>/internal?<parameters>&validation_key=<key>
```
## URL contents

The \<site-id\> is a constant value that identifies a Tizra site. All functions are specified by URL parameters.

### General rules

URLs are case-sensitive, except that we normalize email addresses to
lowercase within the Tizra system, to ease user login.

### URL Parameters
The validation_key parameter is used to secure the URL, and validate its source. It should be the last
parameter specified, and is generated dynamically as described below.

The following parameters are used:

_account_email_

* the email-address of the user. This will automatically become a Tizra account
under which the user will be granted access to the Tizra-hosted content. (This account will be
used for tracking and access control-purposes, not for authentication). This parameter must be
present. To register a login failure (so that we can handle the login process consistently) use
a blank account_email value with a regular encrypted return.

_group_ids_
* a semicolon-separated list of privilege classes to be applied to this account or
session. The access rights will be configured at the Tizra end using our normal access control
and will determine pricing eligibility, and/or access privileges to any content hosted at Tizra.
Any constant values are fine for this parameter, as long as it is only present for registered
attendees.

_target_
* a URL-encoded URL on the tizra site that should be accessed after login by the user.
If this is omitted, the user will go to the site home page.

*u_name* fields
* Tizra accounts can have _user information fields_ (metadata) associated with them if desired. These are useful for customer names, addresses, membership numbers,
user groups, etc. Based on the definition at the Tizra site, this information may be public and revisable by the user, or hidden and for use in managing the site. The fields are configured at any time from the normal Tizra site management interfaces. This protocol allows any such fields to be updated whenever a user logs in.  `u_` will update a one of these fields.

So `u_firstName` specified in a URL would set the `firstName` field on the user account that is being logged in. User fields are always optional. They are case sensitive. If a any field including group_ids is not present in the URL, its value, if any, in the Tizra system, is not changed.

For instance:
```
http://amonline.trb.com/authcallback/10u3t4/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=http://amonline.trb.org/&u_FirstName=Joe&u_LastName=RandomUser&validation_key=75bd9486e54d36b7045513697e6080de
```

Assuming that the `amonline.trb.com` site exists, and that the site-id is correct, and that the validation_key is correct, this would:

1. Create the joe@foo.com account if it does not already exist.

2. Update the group_ids for that account (adminTags at the Tizra end)

3. Update user properties: `FirstName` and `LastName`

4. redirect the user's browser to the page: http://amonline.trb.org/

## Calculation of validation codes

URLs are protected by a shared secret between a Tizra site and the referring site. This secret is required to create a correct URL, and is used to validate the source of an incoming request. The validation code is a cryptographic hash of the time, the content of the URL, and a secret key, so all must match for a URL to be valid.

### Time base

In order to keep synchronization and time zones from being a problem, we need an
absolute time code with low resolution; we start with the Unix standard _milliseconds elapsed since January 1, 1970, 00:00:00 GMT._

This is not affected by daylight savings, and should be obtained by the proper system call, not calculation from local system time. In cases of systems with a different starting date, the time in milliseconds can be adjusted after the GMT time is obtained.

We then round this to a lower accuracy, so that validation is
easy, and the URL is good for a reasonable period of time. Take the Unix time, divide by 1800000 (30 minutes) and truncate the result to an integer. The time code we will use in encryption is the digits of that calculation in base 10, with no leading zeros. Characters should be encoded in Unicode.

### Calculating the validation key

The complete validation URL (without any validation_key) is first constructed:
````
http://amonline.trb.com/authcallback/10u3t4/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=http://amonline.trb.org/&u_FirstName=Joe&u_LastName=RandomUser
```
This should then be appended to the secret key, and the time code appended
to the result, giving something like
```
SecretPasswordhttp://amonline.trb.com/authcallback/10u3t4/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=http://amonline.trb.org/&u_FirstName=Joe&u_LastName=RandomUser384902834989
```

Finally, an MD5 digest of the entire resulting string is
calculated, and that digest is appended to the URL as the value of
the validation_key, giving the result (code not accurate in this example):
```
http://amonline.trb.com/authcallback/10u3t4/internal?account_email=joe@foo.com&group_ids=attendeee;member&target=http://amonline.trb.org/&u_FirstName=Joe&u_LastName=RandomUser&validation_key=75bd9486e54d36b7045513697e6080de
````
The URL must be represented in UTF-8. (Default for Java, but apparently not for ASP.)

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