# When a website sign-in could not be renewed

When a website's saved sign-in dies and the organization keeps its login in 1Password, the platform signs in again by itself. If that stops on a page it did not recognize, the try is listed with a reason naming the page, and the page itself is kept for about 30 days (its text with the login's values hidden, its address, and a screenshot with every field covered). An admin can read it:

```sh
dozaldevs list-platform-app-calls --detailed
dozaldevs get-platform-app-call-evidence "$CALL_ID"
```

Use it to tell the person what the website asked for (a captcha, a passkey, an account picker) so they can sign in themselves. Never retry the sign-in to find out: repeated tries can lock their account.
