# LPT Command Line Interface

LPT (lusid-python-tools) is a toolbox of basic commands for interacting with LUSID. 

## Installing LPT CLI

The LPT CLI is installed during the setup of the lusidtools python package. This can be installed with the following command.

```bash
pip install lusidtools
```

After the installation is complete and one of the three authentication methods below has been setup, run the following command to display tools available from the LPT CLI.

```bash
LPT --help
```

## LPT Authentication

LPT commands can be authenticate using 3 methods: 

1. a *secrets.json* file containing credentials
2. Credentials set as environment variables
3. Authenticated token

for more details on how to create a secrets.json file, setting environment variables or aquiring an authenticated token, see our support page on [Authentication](https://support.finbourne.com/getting-started-with-apis-sdks).

### Authentication using a secrets file

Firstly, LPT will look for a [secrets.json]((https://support.finbourne.com/getting-started-with-apis-sdks)) file containing credentials in the current folder from which the LPT call was made. Alternatively the path to a secrets.json file can be explicitly stated using the `--secrets-file` argument on any LPT call.

### Credentials set as environment variables

If no secrets.json file can be found, then LPT checks for credentials set as environment variables. See the **Using Environment Variables** section of [Getting started with the LUSID API and SDKs](https://support.finbourne.com/getting-started-with-apis-sdks) for details on setting these.

### Authenticated token

If no credentials are found either in a secrets.json or set as environment variables, then the user will be prompted to provide the client name and an authenticated token. See the Authenticating & Generating an Access Token section of  [Getting started with the LUSID API and SDKs](https://support.finbourne.com/getting-started-with-apis-sdks) for details on how to get an Authenticated token. Note that these tokens are reset after a limited amount of time. 

