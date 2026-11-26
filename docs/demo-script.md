# SharePlate demo script

Follow this script for a 20–25 minute presentation of the public site, donor, NGO and volunteer workspaces, food review, delivery evidence, staff approval, and architecture. Quoted passages are ready to say aloud; numbered steps are actions to perform on screen. Allow another 3–5 minutes for the optional payment demonstration.

## Prepare before presenting

After completing the [development setup](development.md), run:

```bash
source .venv/bin/activate
python manage.py migrate
python manage.py seed_demo
python manage.py runserver
```

`seed_demo` deletes and recreates accounts whose email starts with `demo.` and their linked sample records. Use it locally when you intend to reset those records. It also refreshes pickup windows relative to the current time. Rehearse once, then reseed just before presenting. Do not reseed midway through the walkthrough.

Open <http://127.0.0.1:8000/>. Use separate browser profiles or different browsers for each role. Tabs in one profile share login cookies, and multiple private windows may also share a session. With a single session, log out before switching roles.

| Role | Email | Starting state |
| --- | --- | --- |
| Donor | `demo.donor@foodbridge.local` | Listings at several stages |
| NGO | `demo.ngo@foodbridge.local` | Approved, Demo Hope Foundation |
| Volunteer | `demo.volunteer@foodbridge.local` | Approved, available in Bengaluru, one collected pickup |
| Pending NGO | `demo.pending-ngo@foodbridge.local` | Awaiting staff approval |

Every seeded account uses `FoodBridgeDemo123!`. These public sample credentials are for local demonstration accounts only. The seeder retains the older FoodBridge name in email addresses and output; introduce the product as SharePlate.

Prepare these files for upload:

- Food overview: `bridge/management/demo_assets/thali.jpg`.
- Food close-up: `bridge/management/demo_assets/meal-plated.jpg`.
- Delivery and receipt evidence: `bridge/management/demo_assets/food-distribution.jpg`.

The bundled photographs and seeded screening/payment results are illustrative data. They do not document actual handoffs, live AI responses, or real transfers.

For a predictable local walkthrough, leave payments disabled and use human review. Without a Gemini key, submissions go to human review. If Gemini is already configured, rehearse its response and keep `[DEMO] Food safety review required` available for the review segment.

If showing staff approval, prepare an admin account separately with `python manage.py createsuperuser`; the seeder does not create one. Keep this script open outside the projected browser window.

## 1 Introduce the project

**Time: 2 minutes. Open `/`.**

> “SharePlate connects people with surplus food to organizations that can distribute it. Donors describe what is available, NGOs review and receive it, and volunteers collect and deliver it. The application keeps the listing, assignment, and handoff evidence together.”

1. Show the homepage and its explanation of the donation process.
2. Open `/register/` and show the Donor, Volunteer, and NGO choices. Skip creating extra accounts during the main walkthrough.
3. Show `/login/` and briefly point out password recovery.

> “Each role has its own workspace. Staff approval is also required for NGO and volunteer operational access.”

**Checkpoint:** The audience understands the three roles and the purpose of the application.

## 2 Create a food donation

**Time: 4 minutes. Sign in as the donor. Open `/donor/dashboard/`.**

> “The donor can create food listings and follow their progress. Each listing includes food details, photographs, preparation information, and a collection window.”

1. Show the dashboard, `/donations/mine/`, and `/donor/profile/`. Point out the saved Bengaluru city and pickup location.
2. Open `/donations/new/`.
3. Demonstrate **Fill with voice** using **Type instead**. Enter this example and click **Fill the form**:

   > “20 plates of veg biryani cooked at 1 pm, contains cashews, pickup from MG Road between 3 and 5 pm today.”

4. Show that parsed fields are editable. Use **Start speaking** only if microphone permission and browser support have been rehearsed. Review all parsed dates and times before saving.
5. Finish or correct the form using these values:

| Field | Demo value |
| --- | --- |
| Title | `Live demo community lunch` |
| Description | `Vegetarian rice and dal portions for a community kitchen.` |
| Type and condition | Vegetarian, cooked |
| Quantity | 20 plates |
| Prepared at | Today, approximately 30 minutes ago |
| Storage notes | `Covered in clean, insulated food containers.` |
| Allergen notes | `Contains dairy; may contain cashews.` |
| Unpackaged food | Checked |
| Overview and close-up | The prepared food images above |
| Pickup address | `42 MG Road, Bengaluru, Karnataka` |
| Pickup window | Start 15 minutes from now; end 3 hours from now |

Use the date and time displayed by the form and verify the saved values. Keep preparation before pickup and the end after the start. A label photo is optional for unpackaged food; packaged food requires one. If using location lookup, check that its selected location matches the written address.

6. Click **Save donation** and show the screening state.

> “The submission includes overview and close-up photos, plus a label photo for packaged food. Uncertain screening results can go to an NGO reviewer. Visual screening cannot establish freshness, contamination, allergens, or temperature history.”

**Checkpoint:** The new title appears in the donor’s records. Without a Gemini key, it should require human review.

## 3 Review and accept food

**Time: 3 minutes. Switch to the approved NGO session.**

1. Show `/ngo/dashboard/` and `/ngo/profile/`, including Demo Hope Foundation’s details.
2. Open `/donations/food-review/`.
3. Find `Live demo community lunch`, inspect the photos, and click **Approve**. If a configured service already approved or rejected the live submission, demonstrate review with `[DEMO] Food safety review required` instead.

> “The NGO can inspect the submission and make a human review decision. Approval makes it eligible for the next stage. A rejected submission does not enter the pickup queue.”

4. Open `/donations/`, find the approved listing, and open its details.
5. Click **Accept for volunteer delivery**. Remember the accepted title for section 5.

> “NGO acceptance establishes a receiving organization before a volunteer claims the food. The listing can now appear among volunteer pickup opportunities.”

**Checkpoint:** The donation is NGO accepted. Its detail page includes payment wording even with payments disabled; reserve payment actions for the optional segment.

## 4 Finish the existing volunteer assignment

**Time: 2 minutes. Switch to the volunteer session.**

1. Show `/volunteer/dashboard/` and `/volunteer/profile/`. Keep the volunteer available in Bengaluru; point out transport and location sharing preferences.
2. Open `/volunteer/assigned/` and select `[DEMO] Collected - live location`.
3. Show collection and destination navigation links. Open external maps only if ready.
4. Fill the delivery form with recipient name `Demo Hope Foundation`, address `18 Indiranagar, Bengaluru, Karnataka`, and handoff notes `Demo handoff to the receiving coordinator.` Upload the bundled `food-distribution.jpg` and click **Confirm delivery**.

> “A volunteer provides recipient details and photographic evidence. This completes their pickup assignment, while the linked donation awaits NGO confirmation.”

**Checkpoint:** The seeded collected pickup is no longer active. This step is necessary: a volunteer can have only one claimed or collected pickup at a time.

## 5 Follow a new pickup through delivery

**Time: 4 minutes. Stay in the volunteer session.**

1. Open `/volunteer/pickups/`. Show city and date filters; choose Bengaluru or reset filters if needed.
2. Find the listing accepted in section 3 and click **Review pickup**.
3. Point out that exact collection details are hidden before claim. Click **Claim pickup**, then show the revealed details.
4. Click **Mark as collected**.

> “The assignment moves through claimed, collected, and delivered. Only the assigned volunteer can update this pickup.”

5. Before submitting delivery, refresh the donor’s view of this donation to show **In transit**. Show the NGO view too if time allows.
6. If a recent volunteer location is available, show the location card and map link. The seeded location becomes stale after five minutes; show that state honestly. Actual location updates require availability, sharing consent, and browser location access.
7. Return to the volunteer session and submit delivery using the same recipient details and example proof as section 4.
8. Show `/volunteer/history/`. Refresh the donation in the donor and NGO sessions to show the evidence and **Awaiting NGO confirmation** status.

> “The volunteer’s proof is now attached to the handoff. Recording delivery and confirming receipt are separate steps.”

**Current local limitation:** The NGO button **Confirm and pay volunteer** uses a route in the optional payments module. With payments disabled, it returns 404. Do not click it in the default walkthrough or claim this volunteer donation has reached Delivered. Continue with the NGO-managed branch to show completion locally, or follow the optional payment segment.

## 6 Complete an NGO managed donation

**Time: 2 minutes. Switch to the NGO session. Open `/donations/managed/`.**

> “When no eligible volunteer is available, an NGO can take responsibility for collection. That path uses an NGO receipt photo to complete the donation.”

1. Open `[DEMO] NGO takeover awaiting receipt`.
2. Upload the bundled `food-distribution.jpg` under **Confirm receipt**, then click **Upload proof and complete**.
3. Show **Delivered** and the receipt evidence.
4. Refresh the donor’s view of the same record to show completion there too.

**Checkpoint:** A donation has reached Delivered through the NGO-managed workflow.

For a longer demonstration of takeover itself, finish all active volunteer pickups, then switch the volunteer’s availability off. Open an approved available listing as the NGO. If no other eligible volunteer exists in the donor’s city, **Take responsibility** appears. Select it and complete receipt as above. Restore volunteer availability afterward. Use the seeded managed record if other local volunteer accounts make this condition unpredictable.

## 7 Show approval and exception handling

**Time: 2 minutes.**

1. Sign in as the pending NGO in a separate session and show its approval restriction.
2. If an admin session is prepared, open `/admin/`, find NGO profiles, select Demo Pending Food Collective, and run **Approve selected NGO profiles**. Refresh that NGO’s workspace to show the change.
3. Point out the equivalent volunteer approval action in admin.

> “Registration and operational approval are separate. Staff control NGO and volunteer approval through the admin.”

4. As the donor, open `[DEMO] Food safety screening rejected` and show the seeded rejection reason.
5. Show **Edit** and **Cancel donation** on an eligible available listing, without changing the main demo record.

> “The workflow also handles rejected food, cancellations, and pickup windows. If an NGO cannot receive food it has taken responsibility for, rejecting that managed donation before expiry returns it to the available queue.”

For a live rejection example, take over a spare available listing using the conditions in section 6. Before confirming receipt, click **Reject donation**, accept the browser confirmation, and show it back in the available queue. The seeded `[DEMO] NGO rejection reopened listing` illustrates the resulting state if time is limited.

## 8 Explain the implementation and close

**Time: 2 minutes. Open the repository or documentation.**

> “SharePlate uses Django and Python with HTML templates, CSS, and JavaScript. The backend validates forms and permissions, stores donation and pickup states, and controls which actions each role can take.”

| Show | Explain |
| --- | --- |
| `config/urls.py` | Routes requests to the feature apps. |
| `accounts/`, `donors/`, `ngos/`, `volunteers/` | Authentication, role profiles, approval, and workspaces. |
| `donations/models.py`, `volunteers/models.py` | Donation and pickup records preserve the workflow. |
| `donations/services.py`, `volunteers/services.py` | Services enforce transitions and assignment rules. |
| `templates/`, `static/` | Rendered pages and browser assistance for forms and location. |
| `payments/` | Optional Razorpay connection, checkout, confirmation, and payout logic. |
| `render.yaml`, `Dockerfile`, `scripts/entrypoint.sh` | Render configuration, Docker, and Gunicorn startup. |

> “Local development uses SQLite. The production configuration uses PostgreSQL, WhiteNoise for static files, and persistent storage for uploaded evidence. Gemini screening and Razorpay payments are optional integrations.”

Optionally open `/health/` and the [database](database.md) or [deployment](deployment.md) guide. Describe deployment as configured unless you are demonstrating a running deployment.

Close with:

> “We have followed food from a donor’s listing through NGO review and volunteer delivery evidence, and completed an NGO-managed donation with receipt proof. SharePlate gives each participant a clear next step and keeps the food details, assignment, and handoff evidence together.”

## Optional payment demonstration

**Time: 3–5 extra minutes. Use a rehearsed test setup.**

Prepare the complete integration described in the [Render guide](deployment-render.md): enable `FOODBRIDGE_PAYMENTS_ENABLED`, configure the encryption key and matching Razorpay test credentials, connect the NGO, add volunteer payout details, and configure webhooks. Restart after configuration changes. Payment mode requires volunteer payout details before claiming a pickup.

1. Show the NGO connection and volunteer payout profile without exposing credentials or full financial details.
2. Open the donation awaiting confirmation from section 5 as the receiving NGO.
3. Click **Confirm and pay volunteer**. Show that the donation becomes Delivered and a payment record is created.
4. Show the delivery fee on the payment screen; the default is ₹500.
5. Complete checkout with provider-approved test details and show the status after provider confirmation.
6. Explain payout release. Show a processed test payout only if that provider flow is available in your environment.

> “Receipt confirmation, payment collection, and volunteer payout have distinct states. A checkout success screen alone does not establish that a payout has been processed.”

The seeder prints a payment detail URL for `[DEMO] Completed volunteer delivery`. It can illustrate the record when payment routes are enabled, but its processed status is synthetic. Do not present it as a Razorpay transaction.

## Recovery notes

| Problem | Presenter action |
| --- | --- |
| Switching tabs changes the signed-in role | Use separate browser profiles or log out between roles. |
| Microphone fails | Use **Type instead**, then **Fill the form**. |
| Gemini is unavailable | Use human review or the seeded review listing. |
| Volunteer cannot claim | Finish the seeded collected pickup; check availability and approval. In payment mode, check payout details too. |
| Listing is missing from pickups | Check food approval, NGO acceptance, pickup expiry, and city/date filters. |
| Location is stale or unavailable | Show that state and use written addresses or navigation links. |
| **Take responsibility** is absent | Other eligible volunteers may exist. Use the seeded managed donation. |
| Payment action returns 404 | Explain that payments are disabled and demonstrate NGO receipt completion. |
| Pickup windows expired | Reseed before restarting the walkthrough; demo progress will be replaced. |

## Short presentation route

For an 8–10 minute slot, prepare sessions in advance:

1. Introduce the homepage and roles.
2. Show the donor dashboard and form, including typed assistance; skip live submission.
3. Approve `[DEMO] Food safety review required` as the NGO and accept it for volunteer delivery.
4. Finish the seeded collected pickup as the volunteer, then claim the newly accepted listing and mark it collected.
5. Show the donor’s In transit state, then submit volunteer proof and show Awaiting NGO confirmation.
6. Complete `[DEMO] NGO takeover awaiting receipt` with receipt proof.
7. Close with role permissions, architecture, and optional integration boundaries.
