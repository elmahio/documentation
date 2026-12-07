---
title: Change which email address receives alerts
description: How to change which emails you get from each log, send alerts to a colleague, or change the email address on your elmah.io account.
---

# Change which email address receives alerts

Users asking to change where alert emails go usually mean one of three things: their own email settings, a colleague receiving alerts, or the address on their account. Ask which one if the question is unclear.

## Turn emails on or off for yourself

Every user decides which emails they receive from each log. To change your own:

1. Click *Profile* in the menu.
2. Open the *Emails* tab.
3. Check or uncheck the emails you want for each log, then click *Update emails*.

The columns are *Daily Digest*, *New Error*, *Uptime and Heartbeats*, *Impact Increased*, and *New Recommendation*. The checkbox on an organization row checks or unchecks the whole column for all logs in that organization. If you use environments, the environment row does the same for the logs in that environment.

If you have no logs yet, the tab says "No logs".

## Send alerts for a log to someone else

Emails go to the users who are assigned to them on each log. You can't type in an address. To get a colleague's address on the alerts, add them as a user and assign the emails:

1. Add the user to the organization. See [Adding existing users to an organization](https://docs.elmah.io/managing-organisations-and-users/#adding-existing-users-to-an-organization) or [Inviting new users](https://docs.elmah.io/managing-organisations-and-users/#invite-new-users-to-an-organization). Only organization administrators can do this.
2. Go to *Organization settings* and open the *Users* tab.
3. Click the settings button to the right of the user (the tooltip says *Manage log access and emails*).
4. Open the *Emails* tab and check the emails the user should get for each log.

New users don't get access to existing logs automatically, so also give them access on the *Log Access* tab. The user's email address must be verified. Unverified addresses are marked in the *Users* list, where you can click *Resend verification email*. Tell the user before you assign emails, so they don't mark them as spam. See [Managing organizations and users](https://docs.elmah.io/managing-organisations-and-users/).

## Change the email address on your account

The email address is read-only on the *Profile* tab of your profile. To change it, click *Change Email* under the address. Alerts are sent to the address on your account, so this changes where all of your emails go.

If your account uses two-factor authentication, disable it first. The *Change Email* button is hidden while two-factor authentication is on. The button is also hidden for accounts that sign in through an external provider. In that case, change the address with the provider.

## Emails that bounce

If emails to an address bounced, the address is put on an ignore list. The profile shows a warning that the address caused a bounce, and the *Users* list shows a warning icon next to it. Contact support to have the address removed from the ignore list.
