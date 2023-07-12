# Run Registry and CERN SSO Migration

## Introduction

CERN is [migrating to a new SSO solution](https://cern.service-now.com/service-portal?id=outage&n=OTG0072195), which will impact Run Registry and the way it authenticates its users. Complete deprecation of old authentication methods is expected to happen on **September 1st, 2023.**

As of version 1.0.0, the `runregistry` package will be only working with the new CERN SSO. This is directly connected to the release of version 0.4.0 of [`cernrequests`](https://github.com/CMSTrackerDPG/cernrequests), that the `runregistry` package depends on.

## How does that affect you?

**You will not be able to use Grid Certificates** to authenticate and connect programmatically (i.e. via a script) to Run Registry anymore. You will need to register your script/application to CERN's Application Portal, in order to get a Client ID and a Client Secret. See section below for details.

## Upgrading your application to authenticate through the new SSO

> **Warning:**
> As we are still in a transitional period, expect this procedure to slightly change until September 1st.

### Step 1/3: Registering your application

To update your application, you will first need to follow the instructions found in section [`For CERN APIs using the ""new"" SSO` of `cernrequests`](https://github.com/CMSTrackerDPG/cernrequests#for-cern-apis-using-the-new-sso)'s repository.

Once you complete the procedure, you should have **a Client ID and a Client Secret**.

### Step 2/3: Updating your Python packages

Make sure you have the appropriate `cernrequests` version installed: 
```bash
pip install cernrequests>=0.4.1
```

Then, install the **test** `runregistry` package:
```bash
pip install --index-url https://test.pypi.org/simple runregistry==1.0.0
```

> **Note:**
> `runregistry` version 1.0.0 has not been tested thoroughly yet, which is why you will need to install it from the **test** PyPI repository. We will update you through this Wiki once it can be installed through the production PyPI repository.

### Step 3/3: Set your environment variables.

You will need to export the following environment variables before running your application:

```bash
SSO_CLIENT_ID=<your client id>
SSO_CLIENT_SECRET=<your client secret>
ENVIRONMENT=qa
```
You can either do that:
- by exporting those variables directly in your environment or 
- by creating a file named `.env` in the root of your project, containing the lines above.

> **Note:**
> Once version 1.0.0 is released, you should expect to remove the `ENVIRONMENT=qa` from your evnironment variables.

And that should do it. If all went well, you should be now accessing Run Registry through the new CERN SSO.

## Support

Feel free to contact cms-dqm-coreteam@cern.ch in case you face any difficulties.