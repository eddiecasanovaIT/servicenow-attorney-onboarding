# New Attorney Onboarding

A ServiceNow catalog item with an
approval flow, built in a Personal
Developer Instance. Demo data only.

## Problem
Onboarding requests arrive with
missing details and bounce back
and forth.

## What I built
- Catalog item: New Attorney Onboarding
- Variables: laptop model, start date,
  practice group (all required)
- Flow: manager approval, then the
  request closes as Closed Complete

## Screenshots
![Order form](01-catalog-form.png)
![Flow](02-flow.png)
![Closed order](03-ritm-closed.png)
![Approval](04-approval.png)
![Update set contents](05-update-set.png)

## How to test
1. Import new-attorney-onboarding-v1.xml
   (Retrieved Update Sets, then
   Preview and Commit)
2. Create two users: a manager and a
   requester whose Manager is set
3. Give the manager the approver_user
   role
4. Impersonate the requester and order
   the item
5. Approve the request, and the item
   closes automatically

## Notes
Approval was tested by approving the
record as admin. The flow reacts to
the approval state, not to who clicks.

## Next version
- Handle rejected requests
- Add a catalog task to image the laptop
- Add an email notification
- Show an extra field for MacBooks

## Skills shown
Service Catalog, variables, Flow
Designer, approvals, update sets
