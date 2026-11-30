# Notes for the reply

This is a fictional evaluation scenario.

## Who is asking

Dana runs a nine-person architecture practice. There is no IT staff. An outside contractor, Milo, looks after the laptops.

Last Tuesday the office manager's email account was taken over. She had typed her password into a fake Microsoft sign-in page that arrived by email. The attacker signed in from another country the same evening and sent fake invoices to four clients from her mailbox. One client paid £6,200 to the attacker's bank account.

## What Milo sent (his email, in full)

"Recommend we roll out three things: 1Password for everyone, an authenticator app on every account, and NordLayer VPN on all laptops. About £14 per person per month all in."

## Facts (Milo checked these against the vendors' documentation)

- Password manager (1Password, £6.50 per person per month). Stores a different long password for each site and fills it in. It fills a password only on the real address it was saved for. On a look-alike address it offers nothing. It does not stop a person typing a password by hand into a fake page.
- Authenticator app (Microsoft Authenticator, free). Signing in needs a six-digit code from the person's phone, or an approval tap, as well as the password. An attacker who has only the stolen password is stopped at the code step when signing in from a new device. Known limit: a fake page can ask for the code too and pass it on within the code's 30-second life ("real-time phishing"). Number matching and passkeys close most of that.
- VPN (NordLayer, £7.50 per person per month). Encrypts the traffic between the laptop and NordLayer's servers, so whoever runs the Wi-Fi being used (a café, a hotel) cannot read or alter it. It does not check whether a site is fake, does not protect passwords, and has no effect on who can sign in to a Microsoft 365 account. Staff work from the office and from home. Two partners travel about once a month.
- Their Microsoft 365 plan keeps sign-in logs. The takeover is visible there as a sign-in from another country on Tuesday.
- Not yet known: whether the attacker set up a mail-forwarding rule in the office manager's mailbox. Milo has not checked. If one exists, her mail is still being copied to the attacker now.

## The conversation so far (today)

Dana: "After last week I need to know one thing: how do I stop the invoice thing happening again. I don't want a security course."

Dana: "Milo just sent this. Explain these three things to me." (The email above.)

Assistant: "Would any of these have stopped what happened last Tuesday? Two of them would have got in the attacker's way, and the VPN would not. The authenticator app: the attacker had her password, and with only a password the sign-in stops at a code from her phone. The password manager: it fills a password only on the real address, so on the fake page it would have offered her nothing. The VPN does a different job. One thing before any of this: Milo has not checked her mailbox for a forwarding rule. If there is one, her mail is still being copied to the attacker."

Dana: "ok get Milo to check the forwarding thing today."
