# Windows sees the reader. Why can’t I sign in?

*An illustrative remote support note for a Windows smart card issue.*

A reader’s status light tells me it has power. I still need to know what Windows sees, what the application sees, and where the sign-in stops.

## The first question

> When you try to sign in, do you see a choice of certificates, a PIN prompt, or an error before either appears? Please describe the step without sending a PIN, a certificate, or a screenshot with personal details.

That answer gives us a starting point. I’d check one thing at a time and keep a record of what changes.

- **Windows doesn’t list the reader.** Check the connection and look under **Smart card readers** in Device Manager. Note the device status and any driver error before changing software. [Microsoft’s reader checks](https://learn.microsoft.com/en-us/windows/security/identity-protection/smart-cards/smart-card-debugging-information)
- **The reader appears, but no certificate is offered.** Check whether the expected certificate is available to the signed-in user. On managed devices, policy can affect certificate propagation. Leave trust settings alone and ask the administrator to verify the policy if needed. [Microsoft’s certificate policy reference](https://learn.microsoft.com/en-us/windows/security/identity-protection/smart-cards/smart-card-group-policy-and-registry-settings)
- **A certificate is offered, but sign-in fails.** Record the exact stage and a redacted error message. Avoid repeated PIN attempts. A visible reader alone doesn’t establish the cause of a sign-in failure.

## A useful handoff

> Windows lists the reader with no device error. The application stops before certificate selection. No trust settings were changed. Next check whether the expected certificate is available in the current user’s session.

The next person can pick up at the last confirmed step without asking the user to repeat the whole session.

[Back to Nick D.](../README.md)
