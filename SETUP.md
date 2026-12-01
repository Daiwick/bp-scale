# PressureLog setup (Supabase + free hosting)

## 1. Create the project
1. Sign up at supabase.com and create a new project.
2. **Project Settings → API**: copy the **Project URL** and the **anon public** key.
3. Paste both into `SUPABASE_URL` and `SUPABASE_ANON_KEY` near the bottom of `index.html`.
   The anon key is designed to be public; the database rules below protect the data. **Never** put the `service_role` key in this file.

## 2. Create the database (SQL Editor → New query → Run)

```sql
create table public.readings (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null default auth.uid() references auth.users(id) on delete cascade,
  sys int not null check (sys between 50 and 300),
  dia int not null check (dia between 30 and 200),
  pul int not null check (pul between 20 and 250),
  measured_at timestamptz not null,
  category text not null check (category in ('Morning','Afternoon','Evening','Night')),
  arm text not null check (arm in ('Left','Right')),
  position text not null check (position in ('Sitting','Standing','Lying')),
  irregular boolean not null default false,
  notes text check (char_length(notes) <= 500),
  created_at timestamptz not null default now()
);
create index on public.readings (user_id, measured_at desc);

alter table public.readings enable row level security;
create policy "own rows: select" on public.readings for select using (auth.uid() = user_id);
create policy "own rows: insert" on public.readings for insert with check (auth.uid() = user_id);
create policy "own rows: update" on public.readings for update using (auth.uid() = user_id) with check (auth.uid() = user_id);
create policy "own rows: delete" on public.readings for delete using (auth.uid() = user_id);

-- real-time sync across devices
alter publication supabase_realtime add table public.readings;

-- lets a signed-in user permanently delete their own account
create or replace function public.delete_my_account() returns void
language sql security definer set search_path = public, auth as $$
  delete from auth.users where id = auth.uid();
$$;
revoke all on function public.delete_my_account() from public, anon;
grant execute on function public.delete_my_account() to authenticated;
```

## 3. Authentication settings
**Authentication → URL Configuration**: set **Site URL** to your deployed address (add `http://localhost:8080` as a redirect URL for testing). By default Supabase emails a confirmation link at sign-up; keep that on.

## 4. Test locally
In this folder run `python3 -m http.server 8080` and open http://localhost:8080.

## 5. Deploy (pick one)
- **Netlify Drop**: drag the folder onto app.netlify.com/drop.
- **Cloudflare Pages / Vercel / GitHub Pages**: upload the folder; no build step.
Then update the Site URL in step 3 to the final address.

## Notes
- Data lives only in Supabase; the browser stores just the login session.
- The libraries (Supabase, Chart.js, jsPDF) load from CDNs. Pinned versions are in the `<script>` tags.
- Classification defaults follow the 2017 ACC/AHA adult guideline and can be changed under Reports → thresholds.
- This is a tracking tool, not a diagnostic system.
