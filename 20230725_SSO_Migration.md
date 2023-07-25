# Planned SSO Migration on August 7th, 2023

The final date that the Run Registry SSO migration will take place is **Monday, August 7th.**

## Steps to update your client

### Updating from the QA test client

If you are already using the test client mentioned [in the previous post](../20230712_SSO_Migration), follow this procedure.

#### Step 1: Remove the `ENVIRONMENT` variable.

Depending on your setup, you should either edit your `.env` file to remove the `ENVIRONMENT=qa` or to not `export` the `ENVIRONMENT` variable at all.

#### Step 2: Update the `runregistry` package. 

Using the `python` from your virtual environment, run:

```bash
python -m pip uninstall runregistry
python -m pip install runregistry>=1.0.0
```

You should now be using the main production SSO proxy of Run Registry.