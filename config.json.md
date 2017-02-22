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