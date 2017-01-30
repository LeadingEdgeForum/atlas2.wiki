# Prerequisities

## Bluemix

[Bluemix](https://www.ibm.com/cloud-computing/bluemix/) is  a Cloud Foundry based, run and managed by IBM, PaaS. It offers decent features and reasonable free quota, and what's more - it looks like the platform of the future. Once you sign-up, install command line tools, and we are ready to go.

## Stormpath

[Stormpath](https://stormpath.com/) is user management delivered as a service. There is no point in reinventing the wheel, so we use the external, ready to use service.

## MongoDB

[MongoDB](https://www.mongodb.com/) is a free and open-source cross-platform document-oriented database program. Classified as a NoSQL database program, MongoDB uses JSON-like documents with schemas.

Install it and make it running.

## Google - optional
Stormpath offers an out-of-the-box integration with social providers. The code has currently support for Google enabled, so if you want to enable it, too, follow [this link](https://docs.stormpath.com/rest/product-guide/latest/auth_n.html#how-social-authentication-works). Note, that due to the limitation of stormpath, it is not possible to have this configured locally and on the server.

#Steps

* `git clone https://github.com/cdaniel/atlas2.git`
* `cd atlas2`
* Configure the databse
     `src-server/mongodb-helper.js` - there are two options here. First, look at the line that contains `connectionURL = 'mongodb://localhost:27017/atlas2';`. This is a fallback mechanism, useful for developers. If you got the mongodb running on your local machine, you are most probably good to go with this point. If you want to run the tool in Bluemix, you have to configure a mongodb service and give it name `mongodb-atlas2main`. Thanks to Cloud Foundry architecture, the tool will retrieve the connection details itself.

* Configure Stormpath - it is responsible for managing users. 

    * On Cloud Foundry, the tool will use a service named `atlas2-stormpath-credentials`, so you need to create one

        `cf cups atlas2-stormpath-credentials -p '{ "credentials": { "apiKey.id": "KEY_ID", "apiKey.secret": "SECRET", "href": "URL_TO_APP" }}'`.

        The app will retrieve the service and use discovered credentials.

    * Alternatively, you may set up following environmental variables.
        
        * `WM_STORMPATH_APPLICATION`
        * `WM_STORMPATH_API_KEY_ID`
        * `WM_STORMPATH_API_KEY_SECRET`
    
    * Tests require separate auth. Proper authentication is not yet supported, so it is necessary to rely on developer keys. Be careful not to leak it.
        * `WM_STORMPATH_TEST_ACCOUNT1_KEY`
        * `WM_STORMPATH_TEST_ACCOUNT1_SECRET`

* Run tests (locally) `npm install && webpack -p && npm test`

* Set up google api & secret. Once you have obtained Google key and secret, you need to create a cloud foundry user service that will guard thois data. Atlas2 will bind to this service when needed. `cf cups google-social-keys -p '{"key":"KEYHERE", "secret":"SECRETHERE"}'`

* If node will discover the `PRODUCTION` flag, it will redirect all the trafic to the https. You may use those links to obtain a free ssl certificate:
    * <https://www.ibm.com/blogs/bluemix/2014/09/ssl-certificates-bluemix-custom-domains/>
    * <https://www.ibm.com/blogs/bluemix/2016/08/securing-custom-domains-lets-encrypt/>

* Deploy. If the `PRODUCTION` flag is present on the target environment, the tool will use pre-built ui javascript code. You need to build it before deployment by calling `webpack -p`. Deploy by invoking `cf push`.

