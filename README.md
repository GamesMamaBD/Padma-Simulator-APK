# Padma Simulator · v1 (GitHub Actions Android APK Project)

## ১. GitHub দিয়ে APK বানানোর নিয়ম
1. GitHub-এ একটি নতুন Repository বানান (যেমন: `padma-simulator`)।
2. এই ZIP ফাইলটি আনজিপ (extract) করে ভেতরের **সব ফাইল ও ফোল্ডার** (`package.json`, `capacitor.config.json`, `www/`, `.github/`) আপনার নতুন Repo-তে আপলোড/push করুন।
3. GitHub Repo-এর **Actions** ট্যাবে যান → **Build Padma Simulator v1 APK** সিলেক্ট করুন → **Run workflow** চাপুন (push করলে অটোমেটিকও চালু হবে)।
4. ৩–৫ মিনিট পর বিল্ড সবুজ (✅) হলে ভেতরে ঢুকে **Artifacts** থেকে **`Padma-Simulator-v1-APK`** ডাউনলোড করে ফোনে ইনস্টল করুন!

> **নোট:** এই APK-তে `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`, `INTERNET`, এবং `sensorLandscape` ফুলস্ক্রিন পারমিশন অটোমেটিক ইনজেক্ট করা আছে।

---

## ২. Supabase SQL (Update Checker + Broadcast + Saved Songs)
আপনার Supabase Dashboard → **SQL Editor**-এ নিচের SQL কপি-পেস্ট করে **Run** করুন:

```sql
-- ১) App Update Checker & Global Broadcast config
create table if not exists public.app_config (
  id int primary key,
  latest_version_num int not null default 1,
  latest_version_label text not null default 'v1',
  update_url text default '',
  update_message text default '',
  broadcast_msg text default '',
  updated_at timestamptz default now()
);

alter table public.app_config enable row level security;

drop policy if exists "read app_config" on public.app_config;
create policy "read app_config" on public.app_config
  for select using (true);

drop policy if exists "admin write app_config" on public.app_config;
create policy "admin write app_config" on public.app_config
  for all using (public.is_admin()) with check (public.is_admin());

insert into public.app_config (id, latest_version_num, latest_version_label)
values (1, 1, 'v1')
on conflict (id) do nothing;

-- ২) Optional: Persistent Global & Private Messages table
create table if not exists public.messages (
  id bigserial primary key,
  room text not null default 'global',
  sender_id uuid references auth.users(id),
  sender_name text not null default 'মাঝি',
  is_admin boolean not null default false,
  body text not null,
  created_at timestamptz default now()
);

alter table public.messages enable row level security;

drop policy if exists "read messages" on public.messages;
create policy "read messages" on public.messages
  for select using (true);

drop policy if exists "insert messages" on public.messages;
create policy "insert messages" on public.messages
  for insert with check (auth.uid() = sender_id);

-- ৩) Optional: User Saved Songs table (sync across devices)
create table if not exists public.songs (
  id bigserial primary key,
  user_id uuid references auth.users(id) not null,
  title text not null,
  url text not null,
  created_at timestamptz default now()
);

alter table public.songs enable row level security;

drop policy if exists "own songs" on public.songs;
create policy "own songs" on public.songs
  for all using (auth.uid() = user_id) with check (auth.uid() = user_id);
```
