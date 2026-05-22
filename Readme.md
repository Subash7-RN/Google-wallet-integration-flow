## Console Integrations

## Sign up for a Google Wallet API issuer account
- Open the Google Pay & Wallet Console
- Follow the on-screen instructions to create an Issuer account
- Select Google Wallet API
- Confirm you understand the terms of service and privacy policy
- Copy the Issuer ID value to a text editor or other location
- Under the Manage tab, select Set up test accounts
- Add any email addresses you will use in this integration process
- For more information on demo mode, see the [Generic pass prerequisites](https://developers.google.com/wallet/generic/getting-started/onboarding-guide)

## Enable the Google Wallet API
- Sign into the Google Cloud console
- Enable the Google Wallet API (also referred to as Google Pay for Passes API) for your project

## Create a service account and key
- In the Google Cloud console, open Service Accounts
- Enter a name, ID, and description for your service account
- Select CREATE AND CONTINUE
- Select DONE

## Create a service account key
- Select your service account
- Select the KEYS menu
- Select ADD KEY, then Create new key
- Select the JSON key type
- Select CREATE
- You will be prompted to save the key file to your local machine.

## Authorize the service account
- Open the Google Pay & Wallet Console
- Select Users
- Select Invite a user
- Enter the email address of the service account (e.g. test-svc@myproject.iam.gserviceaccount.com)
- Select either Developer or Admin from the Access level drop-down menu
- Select Invite

## Code Integrations

### Backend (Node.js)

### Dependencies

```bash
npm install express cors axios google-auth-library googleapis jsonwebtoken uuid
```

### Generate Google Wallet Class

File: `createClass.js`

```js
const { google } = require('googleapis');
const fs = require('fs');
const path = require('path');
const axios = require('axios');

const serviceAccount = require('./service-account.json');

const SCOPES = ['https://www.googleapis.com/auth/wallet_object.issuer'];

async function createEventTicketClass() {
  const auth = new google.auth.GoogleAuth({
    credentials: serviceAccount,
    scopes: SCOPES,
  });

  const accessToken = await auth.getAccessToken();

  const issuerId = 'issuerId';
  const classId = `${issuerId}.testwallet`;

  const payload = {
    id: classId,
    "issuerName": "ISSUER_NAME",
    "localizedIssuerName": {
      "defaultValue": {
        "language": "en-US",
        "value": "ISSUER_VALUE",
      },
    },
    "logo": {
      "sourceUri": {
        "uri": "https://images.unsplash.com/photo-1475721027785-f74eccf877e2?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=660&h=660",
      },
      "contentDescription": {
        "defaultValue": {
          "language": "en-US",
          "value": "LOGO_IMAGE_DESCRIPTION",
        },
      },
    },
    "eventName": {
      "defaultValue": {
        "language": "en-US",
        "value": "EVENT_VALUE",
      },
    },
    "venue": {
      "name": {
        "defaultValue": {
          "language": "en-US",
          "value": "VENUE_NAME",
        },
      },
      "address": {
        "defaultValue": {
          "language": "en-US",
          "value": "ADDRESS_OF_THE_VENUE",
        },
      },
    },
    "dateTime": {
      "start": "EVENT_DATE_AND_TIME",
    },
    "reviewStatus": "UNDER_REVIEW",
    "hexBackgroundColor": "PASS_BACKGROUND_COLOR",
    "heroImage": {
      "sourceUri": {
        "uri": "https://images.unsplash.com/photo-1501281668745-f7f57925c3b4?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=1032&h=336",
      },
      "contentDescription": {
        "defaultValue": {
          "language": "en-US",
          "value": "HERO_IMAGE_DESCRIPTION",
        },
      },
    },
  };
  
  try {
    const response = await axios.patch(
      `https://walletobjects.googleapis.com/walletobjects/v1/eventTicketClass/${classId}`,

      payload,
      {
        headers: {
          Authorization: `Bearer ${accessToken}`,
          'Content-Type': 'application/json',
        },
      }
    );

    console.log('Class created successfully:', response.data.id);
  } catch (error) {
    if (error.response && error.response.status === 409) {
      console.log(`Class "${classId}" already exists.`);
    } else {
      console.error('Error creating class:', error.response?.data || error.message);
    }
  }
}
```

--- 

### CRUD urls for class creation
- post - `https://walletobjects.googleapis.com/walletobjects/v1/eventTicketClass`
- patch(update) - `https://walletobjects.googleapis.com/walletobjects/v1/eventTicketClass/${classId}`
- get(classInfo) - `https://walletobjects.googleapis.com/walletobjects/v1/eventTicketClass/${classId}`

---


### Express Server to Create Pass JWT

File: `index.js`

```js
const express = require('express');
const jwt = require('jsonwebtoken');
const cors = require('cors');
const { v4: uuidv4 } = require('uuid');
const serviceAccount = require('./service-account.json');

const app = express();
const PORT = process.env.PORT || 5000;
app.use(cors());

app.get('/create-pass', (req, res) => {
  const issuerId = 'issuerId';
  const classId = `${issuerId}.testwallet`;
  const objectId = `${issuerId}.${uuidv4().replace(/-/g, '')}`;

  const payload = {
    iss: serviceAccount.client_email,
    aud: 'google',
    origins: ['*'],
    typ: 'savetowallet',
    payload: {
      eventTicketObjects: [{
        id: objectId,
        classId,
        state: "ACTIVE",
        seatInfo: {
          seat: { defaultValue: { language: "en-us", value: "5" } },
          row: { defaultValue: { language: "en-us", value: "G" } },
          section: { defaultValue: { language: "en-us", value: "40" } },
          gate: { defaultValue: { language: "en-us", value: "3A" } },
        },
        barcode: { type: "QR_CODE", value: "QR_CODE_VALUE" },
      }],
    },
  };

  const token = jwt.sign(payload, serviceAccount.private_key, {
    algorithm: 'RS256',
    header: {
      kid: serviceAccount.private_key_id,
      typ: 'JWT',
      alg: 'RS256',
    },
  });

  res.json({ jwt: token });
});

app.listen(PORT, () => {
  console.log(` Server running at http://localhost:${PORT}`);
});
```

---


### Frontend (React Native)

### Dependencies

```bash
npm install axios react-native-wallet-manager
```

### Android Configurations

- In `android/app/build.gradle`:
- In the `dependencies` section, add the following line with the `latest version` of `play-services-pay`:
You can find the latest version on the [Google Play Services release notes page](https://developers.google.com/android/guides/releases).

```gradle
implementation "com.google.android.gms:play-services-wallet:<latest_version>"
implementation "com.google.android.gms:play-services-pay:16.<latest_version>"
```

In `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

### App.js Sample Logic

```jsx
import React, { useState } from 'react';
import { ActivityIndicator, Image, TouchableOpacity, View } from 'react-native';
import WalletManager from 'react-native-wallet-manager';

export default function App() {
  const [loading, setLoading] = useState(false);

  const addToGoogleWallet = async () => {
    try {
      setLoading(true);
      const response = await fetch('http://localhost:5000/create-pass');
      const { jwt } = await response.json();
      const result = await WalletManager.addPassToGoogleWallet(jwt);
    } catch (error) {
      console.error('Add to Wallet failed:', error);
    } finally {
      setLoading(false);
    }
  };

  return (
    <View style={{ flex: 1, justifyContent: 'center', alignItems: 'center' }}>
      {loading ? (
        <ActivityIndicator size="large" />
      ) : (
        <TouchableOpacity onPress={addToGoogleWallet}>
          <Image
            source={require('./assets/add-wallet.png')}
            style={{ width: 300, height: 80, resizeMode: 'contain' }}
          />
        </TouchableOpacity>
      )}
    </View>
  );
}
```

---

## Setup Guide

1. Create a Google Wallet issuer and download the `service-account.json`.
2. Replace `"issuerId"` in both frontend and backend files with your actual issuer ID.
3. Run `node createClass.js` to create the Wallet Class.
4. Start the backend with `node index.js`.
5. Run the React Native app and test adding the pass.

---

## Useful References

- [Add to Google Wallet Flow](https://developers.google.com/wallet/retail/offers/overview/add-to-google-wallet-flow)
- [Google Wallet Android API Codelab](https://codelabs.developers.google.com/add-to-wallet-android#0)
- [How Classes & Objects Work](https://developers.google.com/wallet/generic/overview/how-classes-objects-work)
- [Google Wallet REST Samples](https://github.com/google-wallet/rest-samples)
- [Request Publishing Access](https://developers.google.com/wallet/tickets/events/test-and-go-live/request-publishing-access)
- [Temporary Issuer ID Generator](https://wallet-lab-tools.web.app/issuers)
- [Event Ticket Pass Builder](https://developers.google.com/wallet/tickets/events/resources/pass-builder)
- [react-native-wallet-manager](https://www.npmjs.com/package/react-native-wallet-manager)

---

## Notes

- Until you request and receive publishing access, passes will display `[TEST ONLY]`.
- To view in web `https://pay.google.com/gp/v/save/<token>`



## Keywords

Google Wallet API, Google Wallet Event Ticket Integration, React Native Google Wallet, Save to Google Wallet, Google Wallet JWT, Google Wallet Passes, Google Wallet API Node.js, Google Wallet Event Ticket Object, Google Wallet Event Ticket Class, React Native Wallet Integration, Google Wallet Android Integration, Google Wallet Pass Generator, Google Wallet REST API, Wallet Object Issuer API, Add to Google Wallet Button

