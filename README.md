# Quick deploy: Career Application Form (dynamic per JobID)

This folder contains a ready-to-host HTML form (`apply.html`) that posts to your Google Apps Script
and dynamically adapts to each job using `?jobId=` in the URL (e.g. `apply.html?jobId=SE-2025-08`).

## 1) Prepare your Google Sheet
Create a Google Sheet with **two tabs**:

**Applicants** (A→N):
```
Timestamp | JobID | JobTitle | Name | Email | Phone | Location | Role | YearsExperience | Skills | ResumeURL | CoverLetter | MatchStatus | Score
```

**Jobs**:
```
JobID | Title | RequiredSkills | MinYears | PreferredLocation | GoodMatchThreshold | ExtraFieldsJSON
```
Example row:
```
SE-2025-08 | Software Engineer | python, react, aws | 3 | usa | 70 | {"skillsPills":["Python","React","AWS","Docker","Kubernetes","PostgreSQL"]}
```

## 2) Apps Script (backend)
Open **Extensions → Apps Script** in the Sheet. Paste the "dynamic backend" code I gave you in chat and **Deploy → Web app** with access **"Anyone with the link"**. Copy the **Web app URL**.

In `apply.html`, replace:
```
const WEB_APP_URL = 'WEB_APP_URL_HERE';
```
with your Web App URL.

## 3) Host the form (free)
- **Netlify**: drag & drop this folder at https://app.netlify.com/drop
- **Vercel**: create new project → import → deploy (static)
- **GitHub Pages**: create repo → add files → Pages → deploy from main branch

Your live link will look like:
```
https://<your-domain-or-netlify-subdomain>/apply.html?jobId=<JobID>
```

## 4) Post a new job
- Add a row in **Jobs** with the new JobID and configs.
- Share the link: `https://.../apply.html?jobId=NEW-ID`

## 5) Optional security
Add a shared secret header in Apps Script (`doPost`) and set it in `fetch()` for basic protection,
or restrict Apps Script to your domain and proxy requests through your backend.

## 6) Troubleshooting
- If the form shows “Missing jobId”, ensure the URL contains `?jobId=...`.
- If “Could not load job configuration”, verify Apps Script is deployed and the Jobs tab has the provided JobID.
- If submissions fail, check Apps Script **Executions** for errors.
