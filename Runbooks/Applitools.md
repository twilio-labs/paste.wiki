# Applitools Runbook

## Getting Started

Ensure you have access to Applitools and that you are added to the `Paste` team. If you do not have access, please request from one of the team leads.

### Finding your personal Applitools API key

1. log in to your applitools account
2. Locate the `User` menu in the top right corner of the window
3. Click the menu to open, and select the option `My API Key`
4. Copy the key and move on to adding environment variables.

> <img width="1792" alt="menu" src="https://user-images.githubusercontent.com/18120906/153527942-75ffb375-d7bc-4b64-b877-07ac6c232dfc.png">

> <img width="1756" alt="view_key" src="https://user-images.githubusercontent.com/18120906/153527955-ee57e6a9-d3b2-4527-b125-fb20b82233d0.png">

### Add local environment variables

Add the following environment variables to your `.env ` file at the root of the monorepo.

```
APPLITOOLS_API_KEY={{ PERSONAL_API_KEY }}
USE_CYPRESS_EYES=false
APPLITOOLS_SERVER_URL=https://twilioeyesapi.applitools.com
APPLITOOLS_BATCH_NAME=local-batch
```

| ENV variable            | Default                                | Description                                                                                 |
| ----------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------- |
| `APPLITOOLS_API_KEY`    | {{PERSONAL_API_KEY}}                   | This is your personal api key, which you will use only if you need to run the VRT locally.  |
| `USE_CYPRESS_EYES`      | `false`                                | This controls whether or not the VRT will run. To test locally, change this value to `true` |
| `APPLITOOLS_SERVER_URL` | `https://twilioeyesapi.applitools.com` | This is our company's Applitools. You should not need to change this value.                 |
| `APPLITOOLS_BATCH_NAME` | `local-batch`                          | This provides a batch name for local runs; you should not need to change this value         |

## Run locally

Run locally
Ensure that you have all the above required environment variables.

The Applitools VRT check runs as a part of our cypress e2e tests.

If `USE_CYPRESS_EYES` is `false`, Applitools will not check for visual regressions. The checks currently run programmatically, meaning the tool will only check for regressions if we explicitly instruct the test to do so.

1. In the root `.env` file, update the value of `USE_CYPRESS_EYES` to be `true`
2. Start Cypress.io[<sup>1</sup>](#1) by running `yarn test:website-gui`
3. Run selected tests by clicking on their names in the GUI

> ℹ️ In order for changes to the environment variables to take effect, you must re-start cypress.

## CI workflow

Below is a flow chart illustrating possible possible results of the VRT run and actions that should be taken.

![applitools_workflow](https://user-images.githubusercontent.com/18120906/153528014-ed80ed14-fda4-4843-bcfe-890072fbe539.png)

