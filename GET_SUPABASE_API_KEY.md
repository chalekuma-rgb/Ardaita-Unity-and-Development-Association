# Supabase Publishable Key Setup

The Flutter app already initializes Supabase in `lib/main.dart`. Its browser-side
key must be a publishable key, which is intended for use in client applications.

## Find the publishable key

1. Open the [Supabase project dashboard](https://supabase.com/dashboard/project/ukgrkpslqgggnuvfqzbb).
2. Open **Settings** → **API Keys**.
3. Copy the **publishable** key. It starts with `sb_publishable_`.
4. In `lib/main.dart`, update the `publishableKey` argument passed to
   `Supabase.initialize` if the key has changed.

Never put a `service_role` or secret key in this Flutter web app. Publishable
keys do not replace database security: configure Row Level Security policies for
the tables used by the contact and volunteer forms.

## Verify the setup

Run the app with `flutter run -d chrome`, submit a contact or volunteer form, and
check the corresponding table in the Supabase dashboard. If a submission fails,
check the browser console and verify the table name, columns, and insert policy
described in [SUPABASE_SETUP.md](./SUPABASE_SETUP.md).
