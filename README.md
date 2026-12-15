# Library Database Management System

A web-based library application built from the supplied project proposal. It supports book catalogue management, member records, borrowing and returns, Supabase authentication, and a PostgreSQL database.

## Team
- Muhammad Anns
- Faiqa Arshad

## Technology
- HTML, CSS, JavaScript
- Supabase Auth
- PostgreSQL (Supabase)
- GitHub and Vercel

## Included MVP features
- Sign up, sign in and sign out
- Book create, read, update, delete and search
- Category selection
- Member directory
- Issue books to registered members
- Record returns and automatically update available copies
- Dashboard summary and recent borrowing activity
- Database relationships and row-level security policies

## 1. Create the Supabase project
1. Visit [Supabase](https://supabase.com/) and create a project.
2. Open **SQL Editor** in your Supabase dashboard.
3. Open `supabase-schema.sql` from this repository, copy its complete contents, and run it.
4. Go to **Project Settings → API** and copy the Project URL and anon/public key.

## 2. Configure the frontend
1. Open `js/config.js`.
2. Replace `YOUR_SUPABASE_PROJECT_URL` with your Supabase Project URL.
3. Replace `YOUR_SUPABASE_ANON_PUBLIC_KEY` with the anon/public key.
4. Never put your Supabase `service_role` key in frontend code or commit it to GitHub.

## 3. Create your administrator account
1. Run the app and create an account using the sign-up form.
2. If Supabase email confirmation is enabled, verify your email first.
3. In Supabase **SQL Editor**, run this command with your own registered email:

```sql
update public.users
set role = 'admin'
where email = 'your-email@example.com';
```

4. Sign out and sign back in. You can now add books and issue them.
5. New registrations are assigned the `member` role automatically. Promote trusted staff accounts to `librarian` through the SQL Editor:

```sql
update public.users
set role = 'librarian'
where email = 'staff-email@example.com';
```

## 4. Run locally
This is a static frontend. After configuring Supabase, run it with a local web server. For example, in VS Code install the Live Server extension, right-click `index.html`, and choose **Open with Live Server**.

You can also use Python:

```bash
python -m http.server 5500
```

Then open `http://localhost:5500`.

## 5. Upload to GitHub
Create a new empty repository on GitHub. In this project folder run:

```bash
git init
git add .
git commit -m "Initial Library Management System"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

## 6. Deploy on Vercel
1. Sign in to [Vercel](https://vercel.com/) with GitHub.
2. Import this repository.
3. Keep the framework preset as **Other** and the build/output settings empty/default.
4. Deploy. The included `vercel.json` routes requests to the static `index.html`.
5. In Supabase **Authentication → URL Configuration**, add your deployed Vercel URL to the Site URL / Redirect URLs.

## Database overview
- `users`: user profiles, roles, contact details and student ID
- `categories`: book categories
- `books`: catalogue and copy counts
- `borrowings`: issue and return transactions
- `fines`: fine amount and payment status (database foundation for a future feature)

Relationships follow the proposal: one user can have many borrowing records; one book can have many borrowing records over time; one category can contain many books; one borrowing can have one fine record.

## Security notes
- Row Level Security (RLS) is enabled on all application tables.
- Members can read their own profile and borrowing history; library staff can manage library operations.
- Only `admin` and `librarian` roles can add/update/delete books or issue/return books.
- The frontend uses the anon/public key. The service-role key must remain private.
- For production, configure Supabase email verification, password recovery, and appropriate allowed redirect URLs.

## Scope notes
Online reservations, automated overdue emails, fine calculation workflows, recommendations, barcode scanning, and student self-service history enhancements are future features in the proposal and are not implemented in this MVP.

## UI/UX design documentation

See [`UI-UX-DESIGN.md`](UI-UX-DESIGN.md) for the premium visual direction, design tokens, screen layouts, reusable components, responsive behaviour, accessibility checklist, role-aware experience and acceptance criteria.
