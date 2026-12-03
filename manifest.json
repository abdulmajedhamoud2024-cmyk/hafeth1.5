-- قاعدة بيانات رفيق الحافظ - الإصدار الثالث
-- تصميم عبد الماجد حمود الشرعبي - 782352422
-- انسخ هذا الكود والصقه في Supabase > SQL Editor > Run

create table if not exists students (
  id text primary key,
  name text not null,
  center text,
  halaqa text,
  total_pages numeric default 0,
  created_at timestamp default now()
);

create table if not exists hifz_records (
  id uuid default gen_random_uuid() primary key,
  student_id text references students(id),
  student_name text,
  surah text,
  from_ayah int,
  to_ayah int,
  pages numeric,
  grade text,
  type text,
  created_at timestamp default now()
);

create table if not exists attendance (
  id uuid default gen_random_uuid() primary key,
  student_id text references students(id),
  student_name text,
  status text,
  reason text,
  created_at timestamp default now()
);

-- تفعيل الحماية
alter table students enable row level security;
alter table hifz_records enable row level security;
alter table attendance enable row level security;

create policy "allow all" on students for all using (true) with check (true);
create policy "allow all" on hifz_records for all using (true) with check (true);
create policy "allow all" on attendance for all using (true) with check (true);