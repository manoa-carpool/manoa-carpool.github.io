# Manoa Carpool

[![ci-badge](https://github.com/manoa-carpool/manoa-carpool/workflows/ci-manoa-carpool/badge.svg)](https://github.com/manoa-carpool/manoa-carpool/actions/workflows/ci.yml)

* [Overview](#overview)
* [Deployment](#deployment)
* [User Guide](#user-guide)
* [Community Feedback](#community-feedback)
* [Developer Guide](#developer-guide)
* [Development History](#development-history)
* [Team Contract](#team-contract)
* [Team](#team)
* [Contact Us](#contact-us)

## Overview

**The problem.** Getting to UH Manoa is a daily headache. Parking passes are expensive and hard to get, the structures fill up early, and the bus can add an hour to a commute from Kapolei, Kaneohe, or Hawaii Kai. At the same time, hundreds of students drive to campus alone every day from the same neighborhoods at roughly the same times. There is no easy way to find them, and no way to know whether a stranger offering a ride is actually a UH student.

**The solution.** Manoa Carpool is a ride-matching app just for the UH Manoa community. Everyone signs up with a verified UH email. Drivers post where they are going, when, and how many seats are open. Riders search for rides going the same way, whether that is to campus, the grocery store, or the beach, and request a seat.

**What makes it different.** Drivers earn points for every confirmed ride, with more points for new riders than for driving the same person again, and climb a leaderboard toward an end-of-year prize. Riders get UH verification, driver ratings, reports, and an optional same-gender ride preference. Each user's schedule, home area, car, preferences, rating, and points shape what they see when they log in.

**Built with:** Next.js, React, Bootstrap 5, PostgreSQL with Prisma, and Vercel.

## Deployment

Manoa Carpool is live on Vercel: **[manoa-carpool-five.vercel.app](https://manoa-carpool-five.vercel.app)**

Every push to `main` redeploys the app automatically. To look around, sign in with the sample account `john@foo.com` (password `changeme`). The data on the site is fake sample data for now.

## User Guide

These screenshots were taken on December 1, 2026 (public pages from the live site; signed-in pages from the local app using seeded sample accounts). The names you see are seeded sample users, not real people.

### Home page

New visitors see what Manoa Carpool is, the next rides leaving soon from the database, and a map of ride activity across Oʻahu (sample activity for now). They can sign up with a UH email address or sign in.

![Home page](images/m2-home.png)

### Find a Ride

Riders see open rides from the database and filter them by starting location and destination. Open a ride's details to request a seat.

![Find a Ride page](images/m2-find-a-ride.png)

### Ride Details

Each ride has its own page with the route map, departure time, driver, car, and open seats. Signed-in riders request a seat here; signed-out visitors are asked to sign in first.

![Ride Details page](images/m2-ride-details.png)

### Offer a Ride (sign-in required)

Drivers post a ride (start, destination, time, and seats) and accept or decline seat requests. Accepting is blocked when the ride is full.

![Offer a Ride page](images/m2-offer-a-ride.png)

### My Rides (sign-in required)

Signed-in users see their own upcoming and past rides as a driver or rider, and can cancel a pending seat request.

![My Rides page](images/m2-my-rides.png)

### Leaderboard

Drivers are ranked by points from the database. You can sort by points, miles, students driven, or rating. When you are signed in, your own row is highlighted.

![Leaderboard page](images/m2-leaderboard.png)

### Sign up and sign in

Sign-up accepts only `@hawaii.edu` email addresses. Signed-in users can change their password from the account menu.

![Sign in page](images/m2-sign-in.png)

### Admin (admin sign-in required)

Admins can view the list of registered users and their roles. Regular users who open `/admin` are redirected to a Not Authorized page.

![Admin page](images/m2-admin.png)

**Not built yet:** the Profile page (the navbar link does not work yet), driver ratings, same-gender ride matching, and the Admin tools beyond the user list are planned for M3.

## Community Feedback

We will test Manoa Carpool with UH Manoa students and post what they tell us here.

## Developer Guide

The application code lives in [manoa-carpool/manoa-carpool](https://github.com/manoa-carpool/manoa-carpool). It is a Next.js app that uses React-Bootstrap, Prisma with PostgreSQL, and NextAuth.

### Install

1. Install [Node.js](https://nodejs.org/) (LTS) and [PostgreSQL](https://www.postgresql.org/download/).
2. Create a local database:

   ```
   createdb manoa-carpool
   ```

3. Clone the repository and install the packages:

   ```
   git clone https://github.com/manoa-carpool/manoa-carpool.git
   cd manoa-carpool
   npm install
   ```

4. Copy `sample.env` to `.env` and fill in your own local values. Never commit `.env`.

   ```
   DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/manoa-carpool?schema=public"
   AUTH_SECRET="any-long-random-string"
   AUTH_URL="http://localhost:3000"
   ```

5. Set up the database and load the sample data:

   ```
   npx prisma migrate dev
   npx prisma generate
   npm run seed
   ```

### Run

```
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The seed creates sample accounts for local development (see the app's README).

### Deploy

The app is deployed on Vercel. Every push to `main` redeploys it, and the Vercel build runs `prisma migrate deploy` before `next build`. The production database and secrets are set in Vercel's environment variables, never in Git.

### Team workflow

1. Every change starts on its own branch named after its GitHub issue: `git checkout main`, `git pull`, `git checkout -b issue-NN`.
2. Commit small and often, then push the branch.
3. Wait for the `ci-manoa-carpool` check on the branch to pass.
4. Merge the latest `main` into your branch, run `npm run lint`, then merge the branch into `main` and push.
5. Never force-push or rebase. An issue is done only when its branch is merged into `main`.

### Testing

Run these from the app folder:

```
npx playwright install
npm run lint
npm run build
npm run playwright
```

The tests use the Page Object Model (page objects live in `tests/pages/`).

The badge at the top of this page shows the latest result of the `ci-manoa-carpool` GitHub Action on `main`. It runs on every push to `main` and to `issue-*` branches, and on pull requests to `main`. Each run:

1. Checks that the branch does not contain a pasted copy of the course template.
2. Sets up a test PostgreSQL database and loads the sample data.
3. Runs ESLint (`npm run lint`).
4. Builds the app (`npm run build`).
5. Runs the Playwright tests (`npm run playwright`) in desktop Chromium, Firefox, and WebKit, and on phone-sized iPhone 15 and Pixel 7 screens.

The Playwright tests currently cover:

**Page availability**

* Every page loads for signed-out visitors, regular users, and admins, and a regular user who opens Admin sees Not Authorized.

**Acceptance tests (full flows)**

* **Sign up:** a new user can sign up, change their password, and sign in with it. An account without a name is asked to add one, and the password changes only with the right current password.
* **Post a ride:** a driver can post a ride (including with class-time presets) and see it in their posted rides. A driver can't post two rides within an hour of each other.
* **Find and request a ride:** a rider can filter rides by location, or drop pickup and drop-off pins and see rides ranked by distance. A new rider can request a ride and see the driver confirm their seat.
* **Accept and meet up:** after a request is accepted, both people get the notification bell, the pickup spot, chat, and the pickup code. The driver and rider see each other live on the ride map. The first driver to accept wins, and the rider's backup request is cancelled.
* **Confirm, rate, and report:** both people confirm a past ride, the driver gets points, and they rate and report each other. Ratings show on Find a Ride, Ride Details, and Drive seat requests.
* **Admin:** an admin can resolve or dismiss a report, sees ratings without the rater's name, and can simulate a completed ride.
* **My Rides and Leaderboard:** My Rides shows only the signed-in user's rides, and Cancel changes a pending request to Cancelled. The Leaderboard ranks users and areas by points and highlights the signed-in user.

## Development History

### Milestone 1: Mockups

Milestone 1 sets up the project, the landing page, and mockups of the main pages. The work is tracked as issues on the [M1 project board](https://github.com/orgs/manoa-carpool/projects/1). Every issue has its own branch named `issue-XX`.

![M1 project board](images/m1-project-board.png)

### Milestone 2: Real data

Milestone 2 connects the pages to the database: posting rides, requesting seats, search and filters, profiles, and the leaderboard, plus Playwright tests. The planned work is on the [M2 project board](https://github.com/orgs/manoa-carpool/projects/2).

In M2, the Leaderboard and My Rides pages read from the database, and the Drive page's Post a Ride form writes new rides to it.

### Milestone 3: Finished app

Milestone 3 adds confirming rides and points, ratings and reports, schedule matching, a live map on the home page, real ride data, and feedback from UH students outside ICS 314. The work is on the [M3 project board](https://github.com/orgs/manoa-carpool/projects/3).

Team presentation slides: [Manoa Carpool Team Presentation (PowerPoint)](slides/manoa-carpool-team-presentation.pptx)

## Team Contract

Read our [Team Contract](https://docs.google.com/document/d/1Sh1EV1R1MCe--T1fCYtrW1gV9HZyTo2VF9naOiUgK1s/edit?tab=t.0).

## Team

Manoa Carpool is built by:

* [Aaron Mundanilkunathil](https://github.com/A-Mundanilkunathil)
* [Robert Keyes](https://github.com/CMDAwesome)
* [Donald Sanchez](https://github.com/donaldsanchez11)
* [Samuel Mattis](https://github.com/smattis96734)

## Contact Us

* GitHub organization: [github.com/manoa-carpool](https://github.com/manoa-carpool)
* Home page repo: [manoa-carpool.github.io](https://github.com/manoa-carpool/manoa-carpool.github.io)
* Application repo: [manoa-carpool](https://github.com/manoa-carpool/manoa-carpool)
* Questions or feedback: open an issue in the [application repo](https://github.com/manoa-carpool/manoa-carpool/issues).
