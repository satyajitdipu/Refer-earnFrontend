# Refer & Earn – Frontend

A React landing page where someone can refer a friend to a course. A form in a modal collects both people's details and posts them to the [Refer-earnBackend](https://github.com/satyajitdipu/Refer-earnBackend) API, and the page lists the referrals already made.

## Stack

React 18, Material UI (MUI 5), Axios.

## Running it

Start the backend first (it listens on `http://localhost:5000`), then:

```bash
npm install
npm start
```

Open http://localhost:3000.

## Project layout

```
src/App.js                      page layout
src/components/HeroSection.js   landing section and the list of referrals
src/components/ReferralModal.js referral form; posts to /api/referrals
```

## Next steps

- Move the API URL into an environment variable instead of `localhost:5000`
- Show form validation errors from the API next to the fields
