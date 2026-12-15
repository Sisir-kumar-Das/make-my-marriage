# V1 sign-off

Date: 15 December 2026

Sisir closed active development at V1. V2 to V5 are paused, not cancelled. This page is the starting point if work resumes.

## What V1 delivers

- Accounts: registration, email verification, login, persistent sessions, logout and password recovery.
- Wedding setup, settings, private cover photo, and deletion with seven-day recovery.
- Ceremonies with venues, schedules and overlap warnings.
- Tasks with assignees, deadlines and repeats, plus checklist templates.
- Members, roles (Admin, Family Member, Viewer) and email invitations.
- Live dashboard, recent activity and profile.

The live app is at <https://make-my-marriage-easy.duckdns.org>.

## State at sign-off

| Check              | Result on 15 December 2026                                                                   |
| ------------------ | -------------------------------------------------------------------------------------------- |
| Released code      | `main` at `0a668f1` contains everything on `DEV` at `a878579`                                |
| Production release | The 24 November GitHub Actions release succeeded                                             |
| Public site        | Home, login, registration and API health returned 200                                        |
| HTTPS certificate  | Valid until 19 February 2027; Caddy renews it automatically                                  |
| Automated tests    | 336 of 336 passed, and lint passed                                                           |
| Not rechecked      | Signed-in flows, email delivery, venue search, scheduled jobs and the database-backed suites |

## Open items

| Item                            | Detail                                                                                                                                        |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| Dependency updates              | Run `npm audit --omit=dev` and release the pending updates. Repeat this from time to time while the app stays public.                         |
| Chrome password warning         | Some sign-in attempts showed a password-reuse warning. A review was requested from Google on 22 November. The result is not recorded.         |
| Venue search in production      | The Maps key was deployed on 24 November. A successful live search and the key's website restriction are not recorded.                        |
| Backups                         | No backup routine for the production database is recorded.                                                                                    |
| Free hosting                    | Oracle can reclaim idle Always Free servers. [ADR-053](decisions/ADR-053-oracle-always-free-production-hosting.md) covers rebuilding the app. |
| Development test data           | Tagged test records are kept until Sisir approves deleting them.                                                                              |
| Real devices and assistive tech | Physical phones and screen readers were not tested.                                                                                           |

## Paused versions

| Version | Planned scope                                                        |
| ------- | -------------------------------------------------------------------- |
| V2      | Guests, guest groups, event invitations, digital invitation and RSVP |
| V3      | Budget, expenses, payments, vendors and notifications                |
| V4      | Accommodation and room allocation                                    |
| V5      | Public wedding website, gallery, photo approval and livestream       |

The full scope is in the [PRD](Make_My_Marriage_PRD_v1.0.md).

## Resuming work

1. Read [AGENTS.md](../AGENTS.md), this page and [PROJECT_STATUS.md](PROJECT_STATUS.md).
2. Use Node.js 24 and run `npm ci`, then `npm audit --omit=dev`, `npm test` and `npm run lint`.
3. Check that the live site, certificate, database and storage still work.
4. Work through the open items above before adding features.
5. Agree the first V2 increment with Sisir before writing code.

Development happens on `DEV`. Merging to `main` deploys to production, and only Sisir merges.
