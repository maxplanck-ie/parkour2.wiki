# Getting Started

## Managing accounts

Parkour has a central user management to register new users, edit or delete
existing users.

![Parkour site administration. Changing users.](user-manual/img/admin_dashboard.png)

Only users with staff status can enter the `/admin` site to add or edit
new users and allocate permissions. This is Django's built-in admin site.
Parkour has not replaced it with a custom panel.

To add a new user, open Parkour and go to `/admin` and
select "add" new user. Enter first name, last name and email address, then
click "Save". No password is set at this point. Instead, the user gets an
email with a link to log in and set their own password. Specify phone number, organization,
principal investigator and cost unit. Multiple cost units can be assigned to
a single user. Depending on the role of the user, set permissions for the
user; choose between: Active, Staff, and Superuser. Click "Save" again to
save the changes to the database.

![Parkour site administration. Add user.](user-manual/img/add_user.png)

## Permissions

A Parkour user can get assigned the following roles:

* **Active**. Users can create requests and view the status of their own
  requests. The user can attach files to a request. An active user will
  only see the request and the libraries and samples windows populated with
  data from own requests. All additional functions of Parkour are hidden for
  an active user.

* **Staff**. Users with the staff permission are typically any laboratory
  personal that is involved in request processing. Such users will see the
  complete Parkour software and all submitted requests and can edit requests
  at any time. Staff users can access administrator area to edit shared
  tables. It is possible to control/restrict access to selected parts of the
  administrators area. Note allocate "staff status" to a user select both,
  "activate" and "staff" in the administration site/permissions.

* **Superuser**. Users with the superuser permission have all the rights of
  staff users, editing rights for all shared tables in the system and the
  rights to add new users. No further restrictions can be set. Note to
  allocate "superuser status" to a user select all, "activate", staff" and
  "superuser" in the administration site/permissions.

## Changing your password

Upon registration in Parkour, a link is sent to your email address and you are
asked to change your password. If you forgot your password, click on "Forgot
password" on the main login page and change your password accordingly.

## Adjusting Parkour Content

To customize Parkour to individual needs a staff user and higher can access
`/admin` and edit shared tables. For instance, to add a new library
preparation protocol or edit/delete an existing protocol, go to
`Shared Tables` and choose **Library Protocols**. Choose **Add Library
Protocol** to add a new protocol. Enter information into the requested
fields and save the changes. Follow the same steps for any other shared
parameter, for example invoicing, sequencers, index types, or pool sizes
(see [Index Generator](Index_Generator)).

Most shared tables (organisms, protocols, analysis types, read lengths,
sequencers, PIs, organizations, index types and pairs, and others) archive a
record instead of deleting it when anything still uses it; permanent deletion
needs a confirmation checkbox, and records used by a library or sample that
reached Sequencing are always archived. The change history (button "History"
on a record) now also covers libraries, samples, users, sequencers, index
types, indices and the cost tables, including archiving. On a Principal
Investigator, "Approval delegates" (master accounts of that PI) receive the
approval emails together with the PI. Each Organism lists the organisms that
may be used as its optional Secondary Organism. Prices are edited directly in
the cost tables (Fixed, Library Preparation, Sequencing); see
[Invoicing](Invoicing).

### Sequencers and Pool Sizes

`Sequencers` and `Pool Sizes` under `Shared Tables` together define
what pools can be created in the [Index Generator](Index_Generator).

When adding a new sequencer, provide the number of lanes and the capacity
of each lane (in reads). Most sequencers support more than one flow cell
size (loading format); add each size as a separate `Sequencer` entry.
For example, `NovaSeq SP XP 800M` (800 M reads total) has 2 lanes of
400 M reads each, and `NovaSeq S1 XP 1.6B` (1600 M reads total) has 2
lanes of 800 M reads each — these are entered as two distinct sequencer
entries.

Once lane capacities are defined under `Sequencers`, go to `Pool
Sizes` and add the available lane or flow cell capacities as pool sizes,
named **Multiplier x Size**. For the `NovaSeq SP XP 800M` example above,
each of the two 400 M-read lanes can be addressed separately, so you would add both
`1x400` (one lane) and `2x400` (both lanes, i.e. the whole flow cell).

![Parkour site administration. Shared tables.](user-manual/img/shared_tables.png)
