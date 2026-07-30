# Password Reset Actions

Daptin's built-in `user_account/reset-password` and
`user_account/reset-password-verify` actions are starter/reference workflows.
They demonstrate how to compose account recovery from ordinary Daptin action
outcomes; they are not a fixed production identity or a complete policy for
every application.

Production applications should define application-owned actions when they need
a real sender domain, mail server, templates, password policy, auditing,
redirects, permissions, or other workflow changes.

## Why Custom Actions Are the Production Extension Point

The built-in flows are themselves schema-managed Daptin actions. They do not
use a special password-reset subsystem unavailable to applications.

The request action is composed from:

```text
user_account GET
→ otp.generate
→ mail.send
```

The verification action is composed from:

```text
user_account GET
→ otp.login.verify
→ random.generate
→ user_account PATCH
→ mail.send
```

An application can copy these outcome sequences, give them application-specific
names, and change the deployment-owned attributes. This preserves the Daptin
action transaction and permission model without requiring a fork, proxy, raw
SQL, or a second backend.

## Starter Limitations

Both built-in starter actions explicitly contain:

```yaml
from: no-reply@localhost
```

That value is suitable only as a local starting point. In particular:

- `mail.default_server_hostname` selects the fallback `mail_server` used by
  `mail.send`; it does not replace an action's explicit `from` address.
- DKIM signing uses the domain from `from`, so the starter sender asks for a
  `localhost` signing identity.
- A production deployment should not create a fake localhost mailbox or
  certificate to make the starter action deliver mail.
- The built-in actions do not accept a sender input. This is intentional: an
  unauthenticated caller must not choose the envelope or visible sender.

## Production Design Rules

Keep these values in the action schema or another server-controlled integration:

- `from`
- `mail_server_hostname`
- subject and trusted template selection
- redirect targets
- password and session policy

Accept only the minimum recovery inputs from the browser, normally `email` and
`otp` for the starter-style flow. Do not expose `from`, mail server, template
paths, permission values, or arbitrary outcome attributes as guest inputs.

Also ensure that:

1. OTP verification occurs before changing the password.
2. The sender exactly matches a configured `mail_account.username`.
3. `mail_server_hostname` matches a configured `mail_server.hostname`.
4. A certificate/private key exists for the sender domain used by DKIM.
5. Guest execution permission is granted only to the intended recovery actions.
6. Invalid OTP attempts remain protected by Daptin's distributed OTP attempt
   and replay controls.
7. Password changes invalidate previously issued JWTs through the account's
   `auth_version` behavior.
8. Logs, action responses, and client notifications do not expose OTPs,
   generated passwords, tokens, or signing material.

## Complete Production Example

The following pair preserves the starter behavior while using a production mail
identity controlled by the action definition. Replace the example hostnames,
copy, and action names for your application.

### Request Action

```yaml
Actions:
  - Name: request_example_password_reset
    Label: Request password reset
    OnType: user_account
    InstanceOptional: true
    InFields:
      - Name: email
        ColumnName: email
        ColumnType: email
        IsNullable: false
    Validations:
      - ColumnName: email
        Tags: email
    Conformations:
      - ColumnName: email
        Tags: email
    OutFields:
      - Type: user_account
        Method: GET
        Reference: user
        SkipInResponse: true
        Attributes:
          query: '[{"column":"email","operator":"is","value":"$email"}]'
      - Type: otp.generate
        Method: EXECUTE
        Reference: otp
        SkipInResponse: true
        Attributes:
          email: "$email"
          purpose: password_reset
      - Type: mail.send
        Method: EXECUTE
        SkipInResponse: true
        Attributes:
          from: "login@example.com"
          to: "~email"
          subject: "Your password reset code"
          body: "Your verification code is: $otp.otp"
          mail_server_hostname: "mail.example.com"
          send_immediately: true
      - Type: client.notify
        Method: ACTIONRESPONSE
        Attributes:
          type: success
          title: Check your email
          message: If the account is eligible, a reset code has been sent.
```

Use non-enumerating public responses appropriate to your threat model. Review
how an earlier user lookup or performer error is surfaced before relying on the
example notification alone to prevent account discovery.

### Verification Action

```yaml
Actions:
  - Name: verify_example_password_reset
    Label: Verify password reset
    OnType: user_account
    InstanceOptional: true
    InFields:
      - Name: email
        ColumnName: email
        ColumnType: email
        IsNullable: false
      - Name: otp
        ColumnName: otp
        ColumnType: value
        IsNullable: false
    Validations:
      - ColumnName: email
        Tags: email
    Conformations:
      - ColumnName: email
        Tags: email
    OutFields:
      - Type: user_account
        Method: GET
        Reference: user
        SkipInResponse: true
        Attributes:
          query: '[{"column":"email","operator":"is","value":"$email"}]'
      - Type: otp.login.verify
        Method: EXECUTE
        SkipInResponse: true
        Attributes:
          otp: "~otp"
          email: "~email"
          purpose: password_reset
      - Type: random.generate
        Method: EXECUTE
        Reference: newPassword
        SkipInResponse: true
        Attributes:
          type: password
      - Type: user_account
        Method: PATCH
        SkipInResponse: true
        Attributes:
          reference_id: "$user[0].reference_id"
          password: "!newPassword.value"
      - Type: mail.send
        Method: EXECUTE
        SkipInResponse: true
        Attributes:
          from: "login@example.com"
          to: "~email"
          subject: "Your password was reset"
          body: "Your new password is: $newPassword.value"
          mail_server_hostname: "mail.example.com"
          send_immediately: true
```

This example intentionally mirrors the starter behavior of generating and
mailing a replacement password. An application may instead let the user choose
a password after verification, use a one-time continuation token, render a
template, or add application-specific audit outcomes. Those are policy choices
for the application-owned action.

## Mail Prerequisites

For the example above, configure:

| Resource | Required value |
|---|---|
| `mail_server.hostname` | `mail.example.com` |
| `mail_account.username` | `login@example.com` |
| `certificate.hostname` | `example.com` with its private key |
| SPF/DKIM/DMARC | Aligned with `example.com` |

`send_immediately: true` attempts delivery before the action returns, but still
uses the outbox. Failed delivery remains available for the scheduled
`process_outbox` retry path.

## Permissions and Deployment

Give custom actions unique names instead of replacing the built-in rows in
place. This makes ownership explicit and avoids startup synchronization making
the deployment ambiguous.

Declare or review action permissions and `AccessGroups` using the normal
schema-managed action controls. Account recovery is commonly guest-reachable,
but only the two reviewed recovery actions should receive that access. Do not
open all actions or all `user_account` mutations to guests.

After deploying schema changes, confirm the action definitions loaded and that
the intended action rows have the expected permissions. Restart when your
schema deployment process requires startup synchronization.

## Verification Checklist

Test the complete flow against the same database and Olric topology used in
production:

1. Submit the request action for a test account.
2. Confirm the message is queued from the configured production sender.
3. Confirm DKIM uses the sender domain and no localhost identity is requested.
4. Confirm an invalid OTP is rejected without changing the password.
5. Confirm a valid OTP changes the password and sends the expected message.
6. Confirm the old password no longer signs in.
7. Confirm JWTs issued before the password change are rejected.
8. Confirm the replacement password or chosen new password signs in.
9. Confirm replaying the OTP fails.
10. Confirm logs and API responses contain no OTP, password, or token material.

## Configuration Matrix

| Setting or attribute | Applies to starter action? | Meaning |
|---|---:|---|
| Explicit action `from` | Yes | Visible/envelope sender used by `mail.send` |
| Action `mail_server_hostname` | When present | Selects the `mail_server` row |
| `backend/mail.default_server_hostname` | Fallback only | Selects a server when the action omits `mail_server_hostname`; never rewrites `from` |
| `backend/password.reset.email.from` | No | Used by the separate legacy/internal `password.reset.begin` performer |
| Guest-supplied `from` | Must not be added | Would let an unauthenticated caller influence server mail identity |

## Do Not Confuse the Two Reset Systems

The schema-managed OTP actions described on this page are different from the
legacy/internal performers:

- `password.reset.begin`
- `password.reset.verify`

The legacy begin performer reads `password.reset.email.from` and stores mail
through `TaskSaveMail` in the local Daptin mailbox path. Configuring that value
does not alter `user_account/reset-password` or
`user_account/reset-password-verify`.

Always identify the exact action endpoint your application invokes before
debugging configuration or delivery.

## Troubleshooting

| Symptom | Likely cause | Resolution |
|---|---|---|
| `certificate not found [localhost]` | The built-in starter still uses `no-reply@localhost` | Deploy an application-owned action with the production sender |
| Configured default mail server is used but sender is still localhost | Server selection and sender identity are separate | Set `from` in the custom action |
| Sender mailbox not found | `from` does not match `mail_account.username` | Create/select the correct mail account |
| DKIM certificate not found | No certificate for the domain after `@` in `from` | Configure the sender-domain certificate/private key |
| Custom request action works but verification fails | Only half of the pair was customized | Deploy and call both application-owned actions |
| Old JWT still appears in a client | Client retained a stale token | Verify the server rejects it, then clear it and sign in again |

## Related Pages

- [[Actions-Overview]]
- [[Custom-Actions]]
- [[User-Actions]]
- [[Production-Mail-Delivery]]
- [[SMTP-Server]]
- [[Two-Factor-Auth]]
- [[Permissions]]
