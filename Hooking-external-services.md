## External services

We are handling *data exchange* with the external world (think google sheets, slack messenger, other APIs) as a first class citizen. 

Data exchange is supposed to cover the following scenarios

- Call an external API when some object in created or updated or deleted
- Call an external API to read data and sync with some internal source

Currently, the following structure is configurable for the rest call

```
    Method: "POST",
    Url:    "$sheetUrl",
    Headers: map[string]interface{}{
// Configurable headers
      "Accept": "application/json",
    },
// configurable body
    Body: map[string]interface{}{
      "values": []string{
        "!Object.keys(subject).sort().map(function(e){return subject[e];})",
      },
    },
// configurable query params
    QueryParams: map[string]interface{}{
      "$key":              "$var",
    },
```

In the samples you can find an example implementation of the above, which syncs data to Google sheet.

Four of the entities defined (using our JSON above) are synced to this Google sheet [3]

- Blog (not posts in Blog)
- Style
- Order
- Vendor

Whenever one of these is created (using one way or another), goms will call (in this demo) gsheet API (API description is read from JSON files). Here is Gsheet API reference [4]

- Oauth connection details configured using JSON files
- Access tokens and refresh tokens: Built-in "Actions" you go through the Oauth2 flow. (again, more on "actions" later)

- Access tokens/Refresh tokens, secrets are encrypted (aes), Passwords are hashed (bcrypt)
