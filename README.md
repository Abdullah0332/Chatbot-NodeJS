# Chatbot-NodeJS

A simple Facebook Messenger chatbot built with Node.js and Express. It receives messages through a webhook and answers with a fixed menu.

## Features

- `GET /webhook` answers the Facebook webhook verification request
- `POST /webhook` receives page messages
- Menu replies: `1` for contact information, `2` for services, `3` for achievements. Any other text returns the menu.

## Built with

Express, body-parser, request. `facebook-bot-messenger` is listed in `package.json` but is not used in the code.

## Getting started

```
npm install
node Chatbot.js
```

The server listens on `http://localhost:8080`.

To connect it to Messenger:

1. Create an app on the Facebook Developer site and link it to a Facebook page.
2. Install ngrok and expose the local port with `ngrok http 8080`.
3. Copy the HTTPS address from ngrok, add `/webhook`, and enter it as the callback URL in the Facebook app.
4. Enter the same verify token that `Chatbot.js` checks in `hub.verify_token`.

## Configuration

There are no environment variables. These values are set in `Chatbot.js`:

- `token`: the Facebook page access token. Supply your own and do not commit it.
- The webhook verify token
- The reply texts, which are placeholders

## Status and limitations

Learning project from 2020. It uses older library versions and version 5.0 of the Facebook Graph API. The `request` package is deprecated.

The reply code passes the request settings as a nested `header` object instead of as top-level options, so `request` receives no URL. This needs to be corrected before replies can be sent.
