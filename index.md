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

Manoa Carpool is live on Vercel: **[manoacarpool.vercel.app](https://manoacarpool.vercel.app)**

Every push to `main` redeploys the app automatically. Sign up with any `@hawaii.edu` email address to try it. The site works on phones as well as laptops, and asks for location permission only during a ride.

## User Guide

These screenshots were taken on December 10, 2026 from the app running locally with seeded sample accounts. The names you see are sample users, not real people.

### Home page

New visitors see what Manoa Carpool is, the next rides leaving soon, and a live map of ride activity across Oʻahu. They can sign up with a UH email address or sign in.

![Home page](images/m3-home.png)

### Sign up and sign in

Sign-up accepts only `@hawaii.edu` email addresses and asks for your first and last name. Signed-in users can change their password from the account menu (the current password is required).

![Sign up page](images/m3-sign-up.png)

### Find a Ride

Riders see every open ride, grouped by day. They can filter by starting location, destination, date, and open seats, or tap the map to drop a pickup and drop-off pin and see the closest rides first. Hovering a ride's bubble on the map shows its details, and clicking it opens the ride. The map stays on Oʻahu.

![Find a Ride page](images/m3-find-a-ride.png)

### Ride Details

Each ride has its own page and code (like `Ride #207`) with the route map, departure time, driver, car, and open seats. Riders request a seat here. You can't book two rides at the same time.

![Ride Details page](images/m3-ride-details.png)

### Offer a Ride (sign-in required)

Drivers post a ride with a start, destination, time, and seats. **Leave now / In 15 min / In 30 min** buttons fill in the time. Destinations include neighborhoods and exact campus spots (Campus Center, Hamilton Library, Sinclair, Lower Campus parking, and more). Drivers accept or decline seat requests; accepting stops when the car is full.

![Offer a Ride page](images/m3-offer-a-ride.png)

### Trip mode: a ride from pickup to drop-off

Once a seat is accepted, the driver and rider each see a **Your trip** card at the top of the ride page that walks them through the ride: **Meet up → On the way → Arrived → Done**.

* **Meet up.** The rider sees the driver's name, car, and pickup spot, plus a 4-digit pickup code. The driver taps **Start trip**, which starts sharing their location and alerts the rider. The rider taps **I'm ready: share my location**. Both can chat and set an exact pickup spot.

| Driver | Rider |
|---|---|
| ![Driver's trip card](images/m3-trip-driver.png) | ![Rider's trip card](images/m3-trip-rider.png) |

* **On the way.** The driver types the rider's code to check them in. If the rider is sharing location, the two phones must be within 0.3 miles of each other, so a code sent by text from across town doesn't work. Both people see each other live on the map, with the pickup (P) and drop-off (🏁) marked. The driver can change the drop-off mid-ride, for example "can you just drop me at Puck's?", and the rider is told.
* **Arrived.** When a phone reaches the drop-off, the app chimes and asks **Finish trip?**
* **Done.** Finishing only works at the drop-off. One tap finishes the ride for both people when the other phone is sharing from the drop-off too. Otherwise each person taps Finish. Both get a **+points** celebration: drivers get 10 points per rider (+5 for a first ride together, up to 2 counted rides a day), and riders get 5.

| Arrived | Done |
|---|---|
| ![Arrived pop-up](images/m3-trip-arrived.png) | ![Ride complete celebration](images/m3-trip-complete.png) |

The app stores only distances for these checks, never where you were.

### Notifications

The bell shows seat requests, accepted and declined seats, trip started, check-in, drop-off changes, chat messages, and ride completions. New alerts pop up with a sound and a buzz while the app is open (sound can be turned off in the bell). Important ones are also emailed.

![Notifications](images/m3-notifications.png)

### My Rides (sign-in required)

Your upcoming and past rides as a driver or rider. After a finished ride you can rate the other person (1–5 stars) or report a problem. Pending requests can be cancelled.

![My Rides page](images/m3-my-rides.png)

### Profile (sign-in required)

Your rider pass shows your points, rating, rides given and taken, and home area. Edit your name and home area, pick an avatar, and add your car on the Driver profile tab.

![Profile page](images/m3-profile.png)

### Leaderboard

Drivers are ranked by points, miles, students driven, or rating, for all time or this semester. The Areas tab ranks neighborhoods. Your own row is highlighted.

![Leaderboard page](images/m3-leaderboard.png)

### Safety and privacy

Explains UH-only sign-up, pickup codes, location sharing (only during a ride, distances only), ratings, and reports.

![Safety page](images/m3-safety.png)

### Admin (admin sign-in required)

Admins see the users, resolve or dismiss reports, simulate a completed ride for demos, and remove sample rides. Regular users who open `/admin` are sent to a Not Authorized page.

![Admin page](images/m3-admin.png)

## Community Feedback

More than 10 real UH students have signed up on the live site and posted or taken rides. Five UH students from outside ICS 314 tried the app and gave us feedback: three rode with us in a real car test around campus, each on their own phone, and two more tried the app on their own.

### Real car test (3 riders)

Here is what the riders told us and what we changed.

| What testers said | What we changed |
|---|---|
| "Shows up as a posted ride, but doesn't bypass the 10 minute rule." Posting rides back to back was blocked. | Turned off the rule that blocked rides close together in time. Each ride still gets its own code, and you can't be booked on two rides at once. |
| They couldn't change the drop-off in the middle of the ride. | The driver can change the drop-off at any time, and riders are told right away. |
| They couldn't tell whether location sharing was working on iPhone. | Each phone shows "sent Xs ago · ±N m", and weak GPS no longer turns sharing off. |
| The driver couldn't see where the ride ends on the live map. | The live map shows the pickup (P) and drop-off (🏁). |
| "No complete ride option for driver." Only the rider could finish, so nobody got points. | Added **Trip mode**: one step-by-step card with Start trip, check-in, an arrival pop-up, and Finish trip. One tap now finishes the ride for both people when both phones are at the drop-off. |
| "Leaderboard not updated with rides." | Points arrive with a "+points" celebration as soon as a ride is finished, and riders earn points too. |
| The notification list didn't fit on a phone. | The notification list now fits phone screens. Alerts also chime, buzz, and pop up while the app is open. |

### Trying the app on their own (2 students)

* **Look and feel:** "very pleasant UI and color scheme," and the phone layout is "functional and nice." The ride cards on Find a Ride felt "a bit busy."
* **Something broken:** anyone can register with a made-up `@hawaii.edu` address. Checking that the address is real (a code sent by email) is on our [Future Work](https://github.com/orgs/manoa-carpool/projects/4) board (#133).
* **Something cool:** "the live map was actually really cool."
* **Would they use it?** Yes, mainly when they can't drive and don't have a friend to ask.

### What we learned

The biggest lesson was that students in a car don't want to read instructions. They want the app to tell them the one next thing to do, so most of our final changes made the app need fewer taps.

## Developer Guide

The application code lives in [manoa-carpool/manoa-carpool](https://github.com/manoa-carpool/manoa-carpool). It is a Next.js 16 (App Router) app that uses React-Bootstrap, Prisma 7 with PostgreSQL, NextAuth, and Leaflet with OpenStreetMap for maps.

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

   Optional settings (the app works without them):

   | Variable | What it does |
   |---|---|
   | `BLOB_READ_WRITE_TOKEN` | Vercel Blob storage for photo uploads |
   | `BREVO_API_KEY`, `EMAIL_FROM`, `EMAIL_FROM_NAME` | Sends email alerts through Brevo. Without them, alerts stay in the app. |
   | `RIDE_OVERLAP_MINUTES` | How close together one person's rides can be (default 60; production uses 0) |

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

Open [http://localhost:3000](http://localhost:3000) and sign in with a seeded account such as `john@foo.com` or `admin@foo.com` (password `changeme`). The seed accounts are listed in `config/settings.development.json`.

To try Trip mode on your own, open the same ride as the driver and as a rider in two browser windows. Then use the browser's developer tools (Sensors → Location) to move each "phone".

### Modify

| Where | What's there |
|---|---|
| `src/app/` | One folder per page (`rides`, `drive`, `my-rides`, `profile`, `leaderboard`, `safety`, `admin`, `auth`) |
| `src/components/` | Shared UI, such as `TripCard`, `LiveRideMap`, `NotificationBell`, `RideCoordination` |
| `src/lib/*Actions.ts` | Server actions. Each reads who you are from the session and returns `{ ok, value }` or `{ ok: false, error }` (see `actionResult.ts`), so error messages reach the user in production. |
| `src/lib/rideCompletion.ts`, `points.ts` | Finishing rides, location checks, and points rules |
| `src/lib/areas.ts` | Neighborhoods and campus spots, with their coordinates and drop-off radius |
| `prisma/schema.prisma` | The data model. Change it, then run `npx prisma migrate dev --name what-changed`. |
| `tests/` | Playwright tests and page objects (`tests/pages/`) |

### Deploy

The app is deployed on Vercel with a Neon PostgreSQL database. Every push to `main` redeploys it. The build script (`scripts/vercel-build.mjs`) runs `prisma migrate deploy` for production builds, then `next build`. The database URL and secrets are set in Vercel's environment variables, never in Git.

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

The tests use the Page Object Model (page objects live in `tests/pages/`). Tests that need location use Playwright's geolocation to move each person's "phone".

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
* **Post a ride:** a driver can post a ride (including with class-time presets) and see it in their posted rides. Ride times that overlap the same person's other rides are refused.
* **Find and request a ride:** a rider can filter rides by location, or drop pickup and drop-off pins and see rides ranked by distance. A new rider can request a ride and see the driver confirm their seat.
* **Accept and meet up:** after a request is accepted, both people get the notification bell, the pickup spot, chat, and the pickup code. The driver and rider see each other live on the ride map. The first driver to accept wins, and the rider's backup request is cancelled.
* **A full trip:** the driver starts the trip and the rider gets an alert. Finishing before check-in is refused. The driver checks the rider in with their code and changes the drop-off mid-ride. Both get the arrival pop-up, finish at the drop-off, and see the points celebration (+15 driver, +5 rider).
* **One-tap finish:** one tap finishes for both when the other phone is at the drop-off, but not for a rider who was checked in seconds ago.
* **Location checks:** finishing away from the drop-off is refused, and exact campus spots use a tight radius.
* **Rate and report:** after a finished ride, the driver and rider rate and report each other. Ratings show on Find a Ride, Ride Details, and Drive seat requests.
* **Admin:** an admin can resolve or dismiss a report, sees ratings without the rater's name, and can simulate a completed ride.
* **My Rides, Profile, and Leaderboard:** My Rides shows only the signed-in user's rides, and Cancel changes a pending request to Cancelled. The profile card shows the right details. The Leaderboard ranks users and areas by points and highlights the signed-in user.
* **Phones:** the live ride box shows that this phone is sending its location, and the notification list fits a phone screen.

## Development History

### Milestone 1: Mockups

Milestone 1 sets up the project, the landing page, and mockups of the main pages. The work is tracked as issues on the [M1 project board](https://github.com/orgs/manoa-carpool/projects/1). Every issue has its own branch named `issue-XX`.

![M1 project board](images/m1-project-board.png)

### Milestone 2: Real data

Milestone 2 connects the pages to the database: posting rides, requesting seats, search and filters, profiles, and the leaderboard, plus Playwright tests. The work is on the [M2 project board](https://github.com/orgs/manoa-carpool/projects/2).

### Milestone 3: Real rides

Milestone 3 turns the app into something you can use in a real car. It adds Trip mode with pickup codes and live location, location-checked finishing and points for drivers and riders, sound and email alerts, ride chat, ratings and reports, the Find a Ride map, profiles and avatars, the safety page, and feedback from UH students outside ICS 314. We tested it with real rides around campus and fixed what broke. The work is on the [M3 project board](https://github.com/orgs/manoa-carpool/projects/3).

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
