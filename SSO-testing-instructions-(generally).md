# Access to testing site

SSO testing and login is done in the tizra "test" site. This has the same content as the staging site, and like the staging site it requires administrative credentials to get access. Unlike the staging site, after you have authenticated as a Tizra administrator, the test site will not actually log in any account (it just flags the current session as being able to see the test site).

At that point, you can test the integration, by logging into the test site again (typically this will involve authenticating with the remote site), and once you are logged in, the rest of the integration can be tested, 