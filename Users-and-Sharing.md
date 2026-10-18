# Users & Sharing

Nommable supports multiple users on one instance. Admins invite people, assign roles, and choose which parts of the library are shared across everyone versus private to each person.

User management is admin-only. Go to **Settings**, then open the **User Management** tab. Sharing settings live on the **Data Management** tab (see "Shared vs. private library" below).

## Roles

There are two roles:

- **Member** (role: `user`) — standard recipe and planning access.
- **Administrator** (role: `admin`) — full settings and user management access.

A few protections apply:

- You cannot change your own role or delete your own account.
- The **System Admin** account (the permanent root account, shown with a **System Admin** badge) cannot be deleted.
- The only remaining administrator cannot be demoted or deleted.

To change someone's role, use the role dropdown in their row of the users table and confirm the change.

## Invite a user

1. On the **User Management** tab, select **Invite User**.
2. Enter the person's **Email Address**.
3. Choose their **Assigned Role**: **Member (Standard recipe & planning access)** or **Administrator (Full settings & user management)**.
4. Select **Create Invitation**.

What happens next depends on email setup (see [Email Setup](https://github.com/mortegaux/nommable/wiki/Email-Setup)):

- **If SMTP is configured:** the invitation email is sent automatically.
- **If SMTP is not configured:** no email is sent. Instead, the dialog shows **Invitation Link Ready** with a **Registration Link**. Select **Copy** and share that link with the person directly. You can also select **Configure SMTP** from the same dialog.

Every invitation has a **Registration Link** (a `/register?token=...` link), even when email was sent — use **Copy** to share it through another channel if needed.

Invitations expire 7 days after they are created. The invited person opens the registration link and completes account setup before it expires.

## Manage pending invitations

On the **User Management** tab, open the **Pending Invitations** tab. Each invitation shows the invited email, role (Administrator or Member), and expiry date. Expired invitations are labeled **Expired**.

For each invitation you can:

- **Copy Link** — copy the registration link to share it manually.
- **Resend** (circular-arrow icon) — resend the email and refresh the expiration date to 7 days from now.
- **Revoke** (trash icon) — cancel the invitation so its link no longer works.

Select **New Invite** to create another invitation.

## Add a user directly

If you do not want to use an invitation link, select **Add User Directly** on the **User Management** tab. Fill in email, first name, last name, username (suggestions appear as you type the name), and role. Nommable generates a password for the new account — share it with the person so they can sign in.

## Manage existing users

The **Active Users** tab lists everyone, with counts for **Total Users**, **Administrators**, **Members**, and **Pending Invites** at the top.

- Use the search box to find someone by name, username, or email, and **Filter Role** to show **All Roles**, **Administrators**, or **Members**.
- The **Joined** column shows when each account was created.
- The key icon (**Reset user password**) resets a user's password. You can enter a custom password or have one generated, then share the temporary password with them.
- The trash icon deletes a user (subject to the protections listed under Roles).

## Shared vs. private library

Admins choose what is shared in **Settings → Data Management**, under **Library Sharing Mode**. There are two modes:

- **Shared Library** — some or all library elements are shared across all users.
- **Per-User Private Library** — every element is private to the user who created it. Each user has a completely isolated account: recipes, collections, favorites, meal plans, shopping lists, pantry items, and batch cooking plans are all private to the user who created them.

In Shared Library mode, toggle each element separately:

- **Shared recipes and tags** — "All users share the same recipe catalog, categories, and tags."
- **Shared collections and favorites** — "All users share custom recipe collections and a unified Favorites list."
- **Shared meal plans and templates** — "All users view and edit the same weekly meal calendar and saved templates."
- **Shared shopping lists** — "All users view, add to, and check off items on the same shopping lists."
- **Shared pantry inventory** — "All users track and update a single shared household pantry."
- **Shared batch cooking plans** — "All users share batch cooking sessions, prep checklists, and stats."

Use **Select All** / **Deselect All** to turn all six on or off at once. The badge shows how many are shared, for example **Shared Library (6/6 Shared)**. When none are shared, the badge reads **Per-User Private Mode**.

You can mix and match — for example, share recipes and meal plans while keeping each person's pantry private. Categories and tags follow the recipe-sharing setting, with per-user category/tag taxonomy scoping when recipes are private.

### Creator attribution badges

Under **Shared recipes and tags** there is a sub-option: **Show who added or created each recipe**. When it is on, recipe cards and detail views show who added or created each recipe. It is only available while **Shared recipes and tags** is on.

The **User Management** tab also has quick toggles for the same two settings: **Shared Recipes: ON / OFF** and, while shared recipes are on, **Show Author: ON / OFF**.

### Choosing during first-run setup

The first-run setup wizard offers the same choice up front: **Shared Household Library** or **Per-User Private Library**, with the same six per-element checkboxes (labeled **Recipes & Tags**, **Collections & Favorites**, **Meal Plans & Templates**, **Shopping Lists**, **Pantry Inventory**, and **Batch Cooking Plans**). You can change the choice later in **Settings → Data Management** at any time.

## See also

- [Email Setup](https://github.com/mortegaux/nommable/wiki/Email-Setup)
- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)
- [Batch Cooking](https://github.com/mortegaux/nommable/wiki/Batch-Cooking)
- [Recipes](https://github.com/mortegaux/nommable/wiki/Recipes)