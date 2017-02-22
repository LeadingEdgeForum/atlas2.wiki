### User management by stormpath, complete signup, forgot password, etc workflows
Requires stormpath to be configured.

    {
        "userProvider" : {
        "type" : "stormpath",
        }
    }


### No password verification.
Login becomes login. Useful for testing.

    {
        "userProvider" : {
        "type" : "passport",
        "strategy" : "anonymous"
        }
    }


### Stormpath via passport
Passport delegates user verification to stormpath. No user management.

    {
        "userProvider" : {
        "type" : "passport",
        "strategy" : "anonymous"
        }
    }

### Google via Passport

    {
        "userProvider" : {
        "type" : "passport",
        "strategy" : "google",
        "clientID" : "465155999503-lfdoopp43thr6q2rl2i8u0kmjst6crv3.apps.googleusercontent.com",
        "clientSecret" : "",
        "callbackURL" : "http://localhost:6001/auth/google/callback"
        }
    }


### LDAP via Passport
This format https://github.com/vesse/passport-ldapauth is used.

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
