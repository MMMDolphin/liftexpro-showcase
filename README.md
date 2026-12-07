# LiftexPro (ERP and field service app for elevator maintenance companies)

Система за фирми, които поддържат асансьори: обекти, дневници, срокове за прегледи, техници на терен, договори и фактури.

LiftexPro is a system for elevator maintenance companies, which look after many elevators in different buildings, each with a monthly inspection and a legally required annual technical inspection. Deadlines used to live in Excel and in someone's head, and technicians phoned the office to report their work. LiftexPro puts the office, the technicians in the field and the building managers in one system, from service logs and deadlines to contracts, invoices, fleet and accounting.

**Live:** https://liftexpro.com · **Case study:** https://saitami.bg/en/liftexpro-elevator-erp · **App Store:** https://apps.apple.com/bg/app/liftexpro/id6759152453

![Dashboard: open tasks, overdue inspections, visits for the day and contract amounts](screenshots/dashboard.webp)

## What it does for the client

- **Every elevator has its own service log.** Each building is a site with its elevators, contacts and maintenance contract; each elevator keeps its technical data, inspections, repairs and non-conformities.
- **Deadlines calculate themselves.** The monthly inspection falls due 31 days after the previous one, under Article 36 of the regulation. An elevator shows as upcoming 7 days before a monthly and 30 days before an annual inspection, and as overdue once missed.
- **Breakdowns are tracked to the end.** Requests and breakdowns sit on a board (open, assigned, in progress, completed), each with site, elevator, priority and technician.
- **The technician works from the phone.** They see their route, start the visit, complete the checklist, take photos and collect a signature. GPS confirms the visit within a radius around the site that the company sets. The inspection lands in the elevator's log and the next due date is calculated.
- **Money and paperwork in the same place.** Maintenance contracts carry a monthly fee and become invoices with one click. Alerts 30, 7 and 1 day ahead protect deadlines for contracts, insurance, vignettes and vehicle inspections. A separate accounting module covers VAT ledgers, declarations for the National Revenue Agency, payroll and revenue by month and by site.
- **Building managers report issues themselves** from their own profile.

Each company is separate and sees only its own data. The system runs in Bulgarian, English, Turkish, Polish and Russian.

## Key features

- Sites and elevators with electronic service logs
- Monthly and annual inspection deadlines calculated according to the regulation
- Requests and breakdowns on a column-based board
- Technician app with checklist, photos and signature
- Visits recorded by GPS within a radius around the site
- Maintenance contracts and one-click invoicing
- Fleet management with insurance, vignette and inspection deadlines, alerts 30, 7 and 1 day ahead
- Accounting, VAT ledgers and declarations for the National Revenue Agency
- Building manager profile with issue reporting
- Five languages, each company's data kept separate

## Architecture

```mermaid
flowchart LR
  office["Office web app"] --> api[".NET API"]
  tech["Technician mobile app"] --> api
  mgr["Building manager profile"] --> api
  api --> db[("PostgreSQL")]
  tech -- "GPS, checklist, photos, signature" --> api
  api --> inv["Contracts and invoicing"]
  api --> acc["Accounting and VAT ledgers"]
  api --> alerts["Deadline alerts"]
```

## Stack

- **Web:** Next.js
- **API:** .NET
- **Mobile:** React Native, Expo
- **Database:** PostgreSQL

## Screenshots

![Requests and breakdowns by column](screenshots/task-board.webp)
Requests and breakdowns by column, with priority, site and technician.

![An elevator's service log](screenshots/elevator-service-log.webp)
An elevator's record: technical data, monthly and annual inspection deadlines, active repair requests.

![One breakdown with GPS radius and minimum on-site time](screenshots/breakdown-detail.webp)
One breakdown: description, elevator, GPS radius, materials and minimum on-site time.

![Maintenance contracts with the invoicing button](screenshots/maintenance-contracts.webp)
Maintenance contracts with the monthly fee and the button that generates invoices.

<img src="screenshots/mobile-tasks.webp" alt="Tasks on the phone" width="300">

The same task board on a phone.

## About

Built and run by [Saitami.bg](https://saitami.bg), custom software from Sofia, Bulgaria. The source code is the client's property and lives in a private repository; this page shows the product.

More of our work: [saitami.bg/en/portfolio](https://saitami.bg/en/portfolio)
