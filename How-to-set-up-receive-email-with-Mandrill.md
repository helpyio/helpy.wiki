Helpy uses a third party email service provider to handle incoming email support requests.  You should sign up for a provider like Mandrill, Sendgrid, Mailgun or others and follow these steps to get your email working. Note, the steps outlined below assume Mandrill, using other providers may vary:

**1. Set up account.** Go to [Mandrill](http://www.mandrill.com/) and sign up for an account (free may work well for small support sites.)

**2. Set up a subdomain for your email.**  This can probably done fairly easily in your domain or web hosting control panel.  

The subdomain needs to be different from the subdomain your Helpy site is hosted on.  For example, your support site might be hosted at the url `support.yourdomain.com`.  You should create a unique subdomain like `inbound.yourdomain.com` exclusively for email.

**3. Add MX records.**  As described from the Mandrill KB, configure two MX records for your new email domain `inbound.yourdomain.com`

![](http://kbcdn.mandrill.com/mx-records.png)

**4. Configure Mandrill** Configure Mandrill to process email:

>To add a new route:

>Go to Inbound in your Mandrill account.
>Click the Routes button next to the inbound domain you want to edit.
>Click the + Add New Route button.
>Enter the full local part or pattern in the first box that appears.
>Enter the webhook URL where Mandrill should POST inbound emails.
>Click the Save button.