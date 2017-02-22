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

### Stormpath via google

    {
        "userProvider" : {
        "type" : "passport",
        "strategy" : "google",
        "clientID" : "465155999503-lfdoopp43thr6q2rl2i8u0kmjst6crv3.apps.googleusercontent.com",
        "clientSecret" : "36v2e6JNLjPax7vmx3xhvwzb",
        "callbackURL" : "http://localhost:6001/auth/google/callback"
    }
}