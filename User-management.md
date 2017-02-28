# Working with new users - Stormpath
This scenario assumes that new users have to register to your service with their emails, and you are responsible for managing their accounts (passwords resets, etc). [Stormpath](https://stormpath.com/) is user management delivered as a service. There is no point in reinventing the wheel, so we use the external, ready to use service.

Following steps are necessary to configure stormpath:
* Have an account there
* Your config.json should look like:


        {
            "userProvider" : {
            "type" : "stormpath",
            }
        }

* Following environment variables needs to be set to values obtained from stormpath account:
        
        * `WM_STORMPATH_APPLICATION`
        * `WM_STORMPATH_API_KEY_ID`
        * `WM_STORMPATH_API_KEY_SECRET`

* On Cloud Foundry, the tool will use a service named `atlas2-stormpath-credentials`, so you need to create one, so the app will be able to discover credentials as needed.

        `cf cups atlas2-stormpath-credentials -p '{ "credentials": { "apiKey.id": "KEY_ID", "apiKey.secret": "SECRET", "href": "URL_TO_APP" }}'`.

        The app will retrieve the service and use discovered credentials.

## Google - optional
Stormpath offers an out-of-the-box integration with social providers. The code has currently support for Google enabled, so if you want to enable it, too, follow [this link](https://docs.stormpath.com/rest/product-guide/latest/auth_n.html#how-social-authentication-works).

# Working with existing users - Stormpath
This scenario assumes that you point to a source of trust saying that everyone who is trusted by the source of trust can login to the service. The source of trust may be f.e. your LDAP directory, or google (and then everyone with google account will be able to log in).


## No verification
This approach is very useful for tests. It accepts all users, and ignores password. It is recommended to use emails as user names.

    {
        "userProvider" : {
        "type" : "passport",
        "strategy" : "anonymous"
        }
    }

## Google
Anybody with google account can login to your system. Important details can be retrieved from your [Google Console](https://console.developers.google.com/apis/credentials). 

    {
        "userProvider" : {
        "type" : "passport",
        "strategy" : "google",
        "clientID" : "465155999503-lfdoopp43thr6q2rl2i8u0kmjst6crv3.apps.googleusercontent.com",
        "clientSecret" : "",
        "callbackURL" : "http://localhost:6001/auth/google/callback"
        }
    }

## LDAP
Thanks to [this](https://github.com/vesse/passport-ldapauth) wonderful extension, the tool can ask LDAP server whether the user should or should not be allowed. Each user should have the `mail` field. The exemplary config uses publicly accessible LDAP server, so you are free to play with it.

    {
        "userProvider": {
        "type": "passport",
        "strategy": "ldap",
        "server": {
            "url": "ldap://ldap.forumsys.com:389",
            "bindDn": "cn=read-only-admin,dc=example,dc=com",
            "searchBase" : "dc=example, dc=com",
            "bindCredentials": "password",
            "searchFilter": "(uid={{username}})"
            }
        }
    }

## Stormpath
Crippled version of the first approach from this page. We are still using Stormpath, but we do not let users to register or change passwords. They can only login if they are already in the stormpath system. The config has to look like this, plus environmental variables have to be configured.

    {
        "userProvider" : {
        "type" : "passport",
        "strategy" : "anonymous"
        }
    }




