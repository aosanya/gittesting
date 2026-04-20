# High-Level Features

## Feature Overview

SharedFarms provides the following top-level capabilities:

---

### 1. Farm Profile & Onboarding
- Register with phone number or email and password
- Create a farm profile: name, location, size, and primary livestock types
- Support for multiple farms per user account (a user may be both a host and an
  owner on different farms)
- Edit profile and farm details at any time

### 2. Farm Dashboard
- At-a-glance summary of animals currently hosted on the farm, grouped by owner
- Pending cost settlements awaiting payment
- Recent events (births, deaths, illness) logged across all animals on the farm
- Quick links to the animal registry, cost ledger, and trusted partners
- Pull-to-refresh; stale data shown during refresh

### 3. Animal Registry
- Register individual animals: species (e.g. goat, sheep, cattle), breed, sex,
  date of birth or acquisition, and owner
- Assign each animal to a host farm (where it physically resides)
- Transfer animals between host farms with a full transfer history
- Owner view: see all your animals regardless of which farm currently houses them
- Animal statuses: `active`, `sold`, `deceased`

### 4. Event Logging
- Log events per animal: birth, death, illness, vaccination, de-worming,
  weight check, breeding, and general notes
- Attach optional photos and a free-text description
- Chronological event history per animal
- Event notifications pushed to the animal's owner when the host farm logs one

### 5. Cost Ledger
- Record costs against a farm's animals: feed, veterinary, labour, and other
- Costs are automatically attributed to the relevant animal owner(s) based on
  their animal count at the time the cost was incurred
- Generate a settlement summary: what each owner owes the host farm for a
  selected period
- Mark settlements as paid to close the period

### 6. Trusted-Partner Management
- A host farm owner invites specific people by phone number or email
- Invitation-based access only — no public discovery or open sign-up
- Roles: **host** (manages the physical farm, logs events and costs) and
  **owner** (views their animals and cost statements, cannot edit farm records)
- Revoke a partner's access at any time

### 7. Notifications
- Push notifications (FCM) for new animal events, settlement requests, and
  partner invitations
- In-app notification centre with read/unread state
- Per-type notification preferences in settings

### 8. Offline Support
- Local cache of the animal registry, recent events, and cost ledger (Hive/Isar)
- Offline banner when connectivity is unavailable
- Write queue: mutations recorded locally and synced on reconnect

---

## What SharedFarms Does NOT Do (v1)

| Out of Scope | Reason |
|---|---|
| In-app payments or escrow | Financial settlements are tracked but paid outside the app in v1 |
| Crop or equipment management | Focus is livestock hosting; other resources deferred to v2 |
| Public marketplace or animal trading | Trust-circle only in v1; no public listings |
| Government compliance or livestock health reporting | Future extension |
| Real-time chat | Event log comments and notifications cover v1 communication needs |


### 3. Crop Tracking
- Create crop entries with type, variety, plot, and planting date
- Log milestones: germination, flowering, pest/disease events, irrigation,
  fertilisation
- Record harvest: date, quantity, and unit (kg / bags / tonnes)
- Chronological crop history per crop entry
- Crop statuses: `active`, `harvested`, `failed`

### 4. Shared Resource Management
- List owned equipment/facilities with availability window and fee notes
- Browse nearby resources by category (tractor, pump, storage, etc.)
- Send, accept, and decline resource requests with date ranges
- Track active loans with borrower identity and return status
- Mark loans as returned to close the loan cycle

### 5. Task Scheduling
- Create tasks with title, description, assignee, due date, and priority
- Task statuses: `pending`, `in_progress`, `completed`, `cancelled`
- 24-hour local push notification reminders
- Overdue task highlighting on the dashboard

### 6. Marketplace
- Create produce listings: crop type, quantity, unit, price, location, and
  available-from date
- Browse all listings filtered by crop type and distance
- Express buyer interest; seller confirms a buyer
- Listings auto-archive after the available-from date passes
- Listing statuses: `active`, `sold`, `archived`

### 7. Community Feed
- Post text updates, photos, and tips to a region-scoped or platform-wide feed
- Like and comment on posts
- Delete own posts and comments

### 8. Notifications
- Push notifications (FCM) for resource requests, task reminders, marketplace
  interest, and post comments
- In-app notification centre with read/unread state
- Per-type notification preferences in settings

### 9. Offline Support
- Local cache of dashboard, crops, tasks, and resource listings (Hive/Isar)
- Offline banner when connectivity is unavailable
- Write queue: mutations recorded locally and synced on reconnect

---

## What SharedFarms Does NOT Do (v1)

| Out of Scope | Reason |
|---|---|
| In-app payments or escrow | Financial transactions deferred to v2 |
| Livestock management | Future extension |
| Custom weather forecasting | Third-party widget only |
| Government compliance reporting | Future extension |
| Real-time chat between users | Community feed + interest-marking covers v1 communication needs |
