# Desk Booking — Business Requirements Document

| Field | Value |
|---|---|
| Document ID | BRD-DEMO-002 |
| Version | 1.1 |
| Date | 2026-12-01 |
| Status | Draft for planning |
| Owner | Product Owner, Workplace team |

## 1. Background

Staff work in the office two or three days a week, and desks are shared. Today people find a free desk by walking
around in the morning. Some days the office is crowded and people go home; other days it is half empty and the
facilities team cannot tell how much space is really needed. People who need a particular kind of desk, such as one
with a monitor or a standing desk, often cannot find one.

## 2. Business objectives

- Staff know before they travel that a desk is waiting for them.
- The office admin controls which desks exist and can take desks out of use without surprising anyone.
- Desks that will not be used are released early so someone else can take them.
- The facilities team gets reliable data on how many desks are used each day.

## 3. Scope

In scope: one office, desks used for whole days, a web app used on desktop and phone browsers.

Out of scope: meeting rooms, half-day or hourly use, several offices, parking, calendar integration, and sign-in (the
app uses the company's existing single sign-on; every user already has a name, an email and a role).

## 4. Stakeholders and users

| Role | Interest |
|---|---|
| Employee | Wants a suitable desk on the days they come in, and to give it up easily when plans change. |
| Office admin | Maintains the office layout, the list of desks and the days the office is closed. Also uses desks like any employee. |
| Facilities manager | Needs daily usage figures; does not use the app day to day. |

## 5. Business requirements

1. The office is organised into floors, and each floor has desks identified by a short label such as "2-14". Desks
   differ in equipment and position; staff care mainly about a monitor, a standing desk and a window seat.
2. The office admin keeps the list of floors and desks up to date: adding, renaming and removing them as the office
   changes. Two desks on the same floor must never share a label.
3. A desk is sometimes unusable for a period, for example while it is repaired. Anyone who was relying on that desk
   during the period must find out by email, and must not be left believing they still have it. A desk that people are
   relying on in the future must not simply disappear from the office.
4. Staff reserve a specific desk for a specific day before they come in, up to two weeks ahead. Nobody may hold more
   than one desk on the same day, and a desk can only ever be held by one person on a given day, even when two people
   try to take it at the same moment. The person who loses should be told the desk was just taken and be able to choose
   another.
5. When choosing, staff should see the whole floor for that day: which desks are free, taken or unusable, and be able
   to narrow the free ones down by equipment and position.
6. The office is closed at weekends and on public holidays. The admin maintains the holiday list, and no desk can be
   reserved for a closed day.
7. Staff can see the desks they have reserved, upcoming and for the last month, and only their own.
8. Plans change. Staff can give up a reservation until 09:00 on the day itself, after which it stands. A desk given up
   is available to others straight away.
9. To reduce desks reserved but left empty, staff receive a reminder email at 17:00 the day before each reservation,
   from which they can give the desk up under the same 09:00 rule.
10. All times in these rules are the office's own time zone, not the time zone of the person's device.
11. Every reservation, release and change to the office layout is recorded with who made it and when, so the
    facilities manager can report on usage.

## 6. Non-functional requirements

- Viewing a floor for a day takes no more than 2 seconds for an office of up to 300 desks.
- Works on current Chrome, Edge, Safari and Firefox, at phone width and above.
- Only office admins can change the office layout or the holiday list.

## 7. Success measures

- 80% of office days are reserved in the app within two months of launch.
- Fewer than 5% of reservations are left unused without being given up, measured by a monthly survey.

## 8. Assumptions

- Single sign-on already provides each user's name, email and whether they are an office admin.
- The company's email service can be used to send notifications and reminders.
