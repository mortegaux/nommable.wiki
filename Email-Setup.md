# Email Setup

Nommable sends email for one purpose: user invitation emails. To send them automatically, an admin configures an SMTP server. Without SMTP, invitations still work — you share the registration link manually instead.

Email setup is admin-only. Go to **Settings**, then open the **Email / SMTP** tab. You can also reach the same form from the **SMTP Settings** button on the **User Management** tab.

## Before you start

You need an SMTP server and credentials for it. Common choices:

- Your email provider's SMTP server (for example, Gmail, Outlook, Fastmail, or iCloud).
- A transactional email service (for example, Mailgun, SendGrid, or Amazon SES).

If your provider uses two-factor authentication, it usually requires an app password rather than your regular account password. The provider presets in the form explain where to create one.

## Configure SMTP

On the **Email / SMTP** tab, fill in the **Email & SMTP Configuration** form:

1. (Optional) Select a **Quick Provider Preset** to fill in the host, port, and encryption mode: **Gmail / Google Workspace**, **Outlook / Microsoft 365**, **Fastmail**, **iCloud Mail**, or **Mailgun / SendGrid / SES**. Each preset shows a hint explaining which username and password to use. You can still edit any field after applying a preset.
2. Enter the **SMTP Host** (required), for example `smtp.gmail.com`.
3. Enter the **SMTP Port** (required; default 587). Changing the port to 465 turns on implicit TLS; changing it to 587 or 25 turns on STARTTLS.
4. Choose the **Encryption / TLS Mode**:
   - **STARTTLS / Explicit TLS (Port 587 / 25 — Recommended)**
   - **Implicit SSL/TLS (Port 465)**
5. Check **Enable automatic email delivery via SMTP** to send invitation emails automatically.
6. Enter the **SMTP Username** (usually your full email address). If the From Email Address is still the default, typing an email address here fills it in.
7. Enter the **SMTP Password / App Password**. If a password is already saved, it shows as **Saved in database (encrypted)** — leave the field blank to keep the existing password.
8. Enter the **From Email Address** (the address invitations appear to come from) and the **From Display Name** (default `Nommable`). For Gmail, iCloud, and Outlook, the From Email Address should match your SMTP Username.
9. Select **Save SMTP Settings**.

The header shows the current status: **SMTP Configured** (with the source, **Environment** or **Database**) or **SMTP Not Configured**. After saving, the confirmation says "SMTP settings saved and active! Invitation emails will now be sent automatically." when SMTP is active.

## Send a test email

Before inviting anyone, verify delivery:

1. In the **Send a Test Email** section, enter a **Recipient email for test** (your own address is filled in by default).
2. Select **Send Test Email**.
3. Check the inbox for the test message. If it does not arrive, re-check the host, port, encryption mode, username, and password, and confirm your provider's app-password requirement.

You can send a test email without saving first — the test uses the values currently in the form.

## If SMTP is not configured

Invitations still work without SMTP. When an admin creates an invitation, Nommable shows **Invitation Link Ready** with a **Registration Link** instead of sending an email. Copy the link and share it with the person directly (see [Users & Sharing](https://github.com/mortegaux/nommable/wiki/Users-and-Sharing)).

If SMTP is configured later, an admin can resend a pending invitation from the **Pending Invitations** tab, which sends the email and refreshes the invitation's 7-day expiry.

## Configuring SMTP with environment variables (optional)

SMTP can also be set through environment variables instead of the Settings form. These are a fallback — settings saved in the form are stored in the database and shown with source **Database**, while values from the environment show source **Environment**:

- `SMTP_HOST`
- `SMTP_PORT`
- `SMTP_SECURE`
- `SMTP_USER`
- `SMTP_PASS`
- `SMTP_FROM`

Set them in your `.env` file (see `.env.example` for the full list). If you use this route, you can still verify delivery with **Send Test Email** in the Settings form.

## See also

- [Users & Sharing](https://github.com/mortegaux/nommable/wiki/Users-and-Sharing)
- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)