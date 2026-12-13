# IP Logger

An open-source project that aims to show people what any website can see about them: their IP address and approximate location, in one simple page.

It's a single static HTML file that looks up your IP, shows you what it found, and logs a visit to a Supabase table. It only runs after you read and accept the privacy policy, and anyone can delete their logged data from the page.

**13+ only.** See [Privacy and compliance](#privacy-and-compliance).

## Features

- Shows your IPv4 and IPv6 addresses, approximate location, timezone, ISP, and more
- Falls back across several lookup services (ipapi.co, ipwho.is, ipify.org) if one fails
- Read-first privacy policy gate: nothing is looked up or logged until you click Accept
- "Under 13?" button in the bottom-left corner that deletes your logged data and stops further logging in that browser
- No build step, no dependencies to install. One HTML file

## How it works

1. On load, the page shows a "Read First Privacy Policy" card. Declining leaves the site.
2. After Accept, the page calls the IP lookup services from your browser and shows the results.
3. It then inserts one row into the `ip_logs` table in Supabase, tagged with a random ID stored in your browser.
4. "Under 13?" calls a database function that deletes the rows tied to that browser ID (and, if you use the optional version below, the caller's IP), then turns logging off for that browser.

## Setup

You need a free Supabase account. Supabase is the hosted database that stores the log table. If you've never used it, start with the tutorial below.

### Tutorial: create a Supabase project

1. **Make an account.** Search for Supabase, open its website, and sign up (GitHub login works).
2. **Create a project.** In the dashboard, create a new organization if asked (the free plan is fine), then click **New project**.
3. **Fill in the details.**
   - **Name:** anything, such as `ip-logger`.
   - **Database password:** generate a strong one and save it in a password manager. You won't need it for this project, but you can't view it later.
   - **Region:** pick the one closest to most of your visitors.
4. **Wait for setup.** The project takes a minute or two to finish creating. When the dashboard loads normally, it's ready.
5. **Open the SQL Editor.** Click **SQL Editor** in the left sidebar, then **New query**. You'll paste the SQL from steps 1 and 2 below here, one block at a time, and click **Run** after each.
6. **Find your Project URL and publishable key.** Open **Settings**, then **API Keys**, and copy the **publishable key** (it starts with `sb_publishable_`). If you don't see one, click **Create new API Keys** first. Your **Project URL** looks like `https://YOUR-PROJECT-REF.supabase.co`. You can find it in the **Connect** dialog at the top of the project or under **Settings**, then **Data API**. Dashboard labels change now and then, so if something has moved, look for those two values nearby.
7. **Only use the publishable key.** Never put a secret key (`sb_secret_...`) or the service role key in this project's HTML. Anything in the page is public.

Once you have the project, the URL, and the key, continue below.

### 1. Create the table

```sql
create table ip_logs (
  id uuid primary key default gen_random_uuid(),
  created_at timestamptz not null default now(),
  client_id uuid,
  ip_address text,
  ipv4 text,
  ipv6 text,
  user_agent text,
  source text,
  city text,
  region text,
  country text,
  latitude double precision,
  longitude double precision,
  details jsonb
);

alter table ip_logs enable row level security;

-- Visitors can add rows, and nothing else
create policy "anyone can insert"
  on ip_logs for insert
  to anon
  with check (true);
```

Do not add select, update, or delete policies for `anon`. Your publishable key is visible in the page source, so anyone can use it. Row-level security is what protects your logged data.

### 2. Add the delete function

```sql
create or replace function delete_my_ip_logs(p_client_id uuid)
returns integer
language plpgsql
security definer
set search_path = public
as $$
declare
  n integer;
  caller_ip text;
begin
  caller_ip := trim(split_part(
    coalesce(current_setting('request.headers', true)::json->>'x-forwarded-for', ''), ',', 1));

  delete from ip_logs
  where client_id = p_client_id
     or (caller_ip <> '' and (ip_address = caller_ip
                              or ipv4 = caller_ip
                              or ipv6 = caller_ip));

  get diagnostics n = row_count;
  return n;
end;
$$;

revoke all on function delete_my_ip_logs(uuid) from public;
grant execute on function delete_my_ip_logs(uuid) to anon;
```

To match only on the browser ID, remove the `or (...)` part of the `where` clause.

### 3. Add your project details

In the HTML file, replace these two values with your own:

```js
const SUPABASE_URL = "https://YOUR-PROJECT.supabase.co";
const SUPABASE_ANON_KEY = "YOUR-PUBLISHABLE-KEY";
```

Use the publishable (anon) key only. Never put a service role key in this file.

### 4. (Optional) Delete old logs automatically

If you promise a retention period in your privacy policy, enforce it. With `pg_cron` enabled:

```sql
select cron.schedule(
  'purge-old-ip-logs',
  '0 3 * * *',
  $$ delete from ip_logs where created_at < now() - interval '3 months' $$
);
```

### 5. Host it

It's a static file, so GitHub Pages, Netlify, or Cloudflare Pages all work. Rename the file to `index.html` if your host expects that.

## Privacy and compliance

- The site is for people 13 and older. The accept card asks visitors to confirm their age, and the policy says what happens if someone under 13 uses it anyway.
- Logged data: IP address, approximate location, network details, browser user agent, a random browser ID, and the lookup service's response.
- Third parties that receive a visitor's IP: ipapi.co, ipwho.is, ipify.org (lookups) and Supabase (storage).
- Logs are kept for up to 3 months.
- Deletion: use the "Under 13?" button on the page, or email heckerz87@proton.me.

If you fork this, update the privacy policy text, retention period, and contact email in the HTML so they match what you actually do.

This is a hobby project, and nothing here is legal advice. Privacy laws such as COPPA and California's Invasion of Privacy Act (CIPA) may apply to you depending on who uses your copy. If it grows beyond a small project, talk to a privacy attorney.

## License

Add a `LICENSE` file before publishing. [MIT](https://choosealicense.com/licenses/mit/) is a common choice for small open-source projects.
