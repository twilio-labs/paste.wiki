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

<div style="background-color: #d4edda; color: #155724; padding: 5px; border-radius: 5px; margin-top: 20px; margin-bottom: 20px; display: flex; column-gap:10px;">
<span style="font-weight: bold; display: inherit; column-gap: 5px; align-items: center;"><svg style="height: 1em" aria-hidden="true" focusable="false" data-prefix="fas" data-icon="lightbulb" role="img" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 352 512" data-fa-i2svg=""><path fill="currentColor" d="M96.06 454.35c.01 6.29 1.87 12.45 5.36 17.69l17.09 25.69a31.99 31.99 0 0 0 26.64 14.28h61.71a31.99 31.99 0 0 0 26.64-14.28l17.09-25.69a31.989 31.989 0 0 0 5.36-17.69l.04-38.35H96.01l.05 38.35zM0 176c0 44.37 16.45 84.85 43.56 115.78 16.52 18.85 42.36 58.23 52.21 91.45.04.26.07.52.11.78h160.24c.04-.26.07-.51.11-.78 9.85-33.22 35.69-72.6 52.21-91.45C335.55 260.85 352 220.37 352 176 352 78.61 272.91-.3 175.45 0 73.44.31 0 82.97 0 176zm176-80c-44.11 0-80 35.89-80 80 0 8.84-7.16 16-16 16s-16-7.16-16-16c0-61.76 50.24-112 112-112 8.84 0 16 7.16 16 16s-7.16 16-16 16z"></path></svg>Hint: </span>
<span>In order for changes to the environment variables to take effect, you must re-start cypress.</span>
</div>

## CI workflow

Below is a flow chart illustrating possible possible results of the VRT run and actions that should be taken.

![applitools_workflow](https://user-images.githubusercontent.com/18120906/153528014-ed80ed14-fda4-4843-bcfe-890072fbe539.png)

