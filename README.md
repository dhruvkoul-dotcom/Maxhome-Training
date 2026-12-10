# Real Estate Onboarding Training

A web app that teaches new hires how US residential real estate works and how its rules change from state to state. New hires read short lesson pages, take a numbered quiz after each section, and need **80%** to unlock the next section. Admins see every person's progress and quiz scores.

- **New hire view:** sign in, work through 4 sections (19 lesson pages), and take Quiz 1 to Quiz 4. You can retake a quiz as often as you need to.
- **Admin view:** invite people by email, see each person's status, pages read, and best score and attempt count for each quiz. Click a person to see every attempt and which questions they missed. You can export everything to CSV.

The app is plain HTML, CSS and JavaScript, with no build step. Logins and scores are stored in [Supabase](https://supabase.com), a hosted Postgres database with built-in sign-in. Its free tier covers this use.

---

## Try it in 1 minute (demo mode)

Open `index.html` in a browser. Until Supabase is connected, the app runs in **demo mode**, with data saved only in that browser:

| Role | Email | Password |
|---|---|---|
| Admin | admin@demo.com | demo1234 |
| New hire | newhire@demo.com | demo1234 |

To reset demo data, clear the site data in your browser.

---

## Project layout

```
index.html                 the single page that loads everything
css/styles.css             styles (colors come from js/config.js)
js/config.js               ← BRANDING, pass mark and Supabase keys
js/data.js                 talks to Supabase (or demo storage)
js/app.js                  screens: login, training, quizzes, admin
content/training.js        ← ALL LESSON PAGES AND QUIZ QUESTIONS
assets/logo.svg            ← replace with your logo
supabase/schema.sql        database tables and security rules
supabase/functions/invite-user/   server function that emails invites
```

---

## Editing content

Everything learners see is in **`content/training.js`**.

- Each **section** has `pages` (lesson pages) and one `quiz`. Quizzes are numbered automatically in section order.
- A page `body` is HTML. Use `<div class="callout">…</div>` for a highlighted box. Add `warn` or `good` to the class for amber or green.
- In a question, `answer` is the position of the correct option, **starting at 0**.
- Each question's `source` field says where it came from: the original quiz doc, or `"New"` for questions written from the State Differences module that still need review.
- **Don't change an `id` once people have started.** Progress and scores are saved against it. To replace a quiz completely (for example, next quarter's update), give it a new `id`.

### Quarterly refresh
1. Update the Quarterly Update section's pages and questions.
2. Change the quiz `id` (for example `quiz-q2-2027`) so everyone starts fresh.
3. To let existing staff take it without redoing onboarding, set `alwaysOpen: true` on that section.

---

## Branding

Edit `js/config.js`:

```js
companyName: "MaxHome",
appName: "Real Estate Onboarding",
logo: "assets/logo.svg",          // drop your logo in assets/ and point to it
colors: { primary: "#1f4e79", primaryDark: "#163a5a", accent: "#c8963e" },
passingPercent: 80,
```

---

## Going live

### 1. Create a Supabase project
1. Sign up at supabase.com and create a project. Note the database password.
2. Go to **SQL Editor → New query**, paste the contents of `supabase/schema.sql`, and click **Run**.

### 2. Connect the app
1. Go to **Project Settings → API**.
2. Copy the **Project URL** and the **anon public** key into `js/config.js`:
   ```js
   supabaseUrl: "https://xxxx.supabase.co",
   supabaseAnonKey: "eyJ...",
   ```
   The anon key is safe to commit. The security rules in `schema.sql` control what each person can see. **Never** put the `service_role` key in this repo.

### 3. Create your own admin login
1. Go to **Authentication → Users → Add user → Create new user**. Enter your email and a password, and tick "Auto confirm".
2. In the SQL Editor, run:
   ```sql
   update public.profiles set role = 'admin' where email = 'you@yourcompany.com';
   ```

### 4. Lock down sign-up and set the site address
- Go to **Authentication → Providers → Email** (or **Sign In / Providers**) and turn **off** "Allow new users to sign up". People can then only join through an admin invite.
- Go to **Authentication → URL Configuration**:
  - **Site URL:** where the app is hosted, for example `https://yourname.github.io/re-training/`
  - **Redirect URLs:** add the same address. Invite and password reset links send people there.

### 5. Deploy the invite function
This server-side function lets the **Add a new hire** form send invitation emails.

```bash
npm install -g supabase        # or: brew install supabase/tap/supabase
supabase login
supabase link --project-ref YOUR_PROJECT_REF   # the "xxxx" in your project URL
supabase functions deploy invite-user
```

> Supabase's built-in email has a low hourly limit. For real use, add your company's SMTP server under **Project Settings → Authentication → SMTP Settings**. You can also customize the invite email under **Authentication → Email Templates**.

### 6. Host it on GitHub
```bash
git init
git add .
git commit -m "Real estate onboarding training app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/re-training.git
git push -u origin main
```
Then go to **Settings → Pages → Source: Deploy from a branch → main / root**.

> **Private repos:** GitHub Pages on a *private* repo needs a paid plan (GitHub Pro for personal accounts). On **GitHub Enterprise Cloud** you can also set the Pages site to *private*, so only people in your organization can open it. Logins and scores are protected by Supabase either way.

### 7. Move to the company GitHub later
Either:
- **Transfer the repo:** go to **Settings → General → Danger Zone → Transfer ownership**, choose the company organization, then turn Pages back on there. Or:
- **Push to a new company repo:**
  ```bash
  git remote set-url origin https://github.com/YOUR-COMPANY/re-training.git
  git push -u origin main
  ```

After moving, update the **Site URL** and **Redirect URLs** in Supabase (step 4) to the new address.

---

## How it works (for whoever maintains it)

- **Unlocking:** a section opens when the previous section's quiz has at least one passing attempt. A learner must open every page in a section before taking its quiz. You can change this with `requireAllPagesBeforeQuiz` in `config.js`.
- **Failed attempts** show which answers were wrong but not the correct answers, so a retake still tests knowledge. On a pass, the full answer key and explanations are shown. You can change this with `revealAnswersOnFail` in `config.js`.
- **Security:** the database rules let new hires read and add only their own rows, and admins can read everyone's. Quiz attempts can't be edited or deleted from the app. Scoring happens in the browser, which is fine for internal training. If scores ever have consequences for performance reviews, move grading into a database function.
- **Removing someone:** go to **Supabase → Authentication → Users → Delete user**. Their progress is deleted with them.

*Content is internal training, not legal advice. Each state profile should be reviewed by a licensed contact and re-checked every quarter.*
