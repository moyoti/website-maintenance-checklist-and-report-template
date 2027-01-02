# Restaurant website launch checklist

Before handing over a restaurant site, give someone who has never seen it a phone. Ask them: **Can you find the price of a main course, check whether the kitchen is open tonight and tell me how to get a table?** Don't point out the buttons. Note where they pause.

## 1. Can guests read the menu?

- [ ] Open the site on a narrow phone screen. Read the longest dish name and its price without scrolling sideways.
- [ ] Compare three items against the owner's current menu: a standard dish, a size upgrade and a seasonal item. Check currency and any extra charges.
- [ ] Turn off images. Dish names, prices and the restaurant's contact details should still be readable as text.
- [ ] Ask the owner to confirm dietary labels and allergy information. Don't infer either from a dish name.

## 2. Can guests get there at the right time?

- [ ] Compare the homepage, menu and footer. Make sure last orders, closing time and holiday exceptions agree.
- [ ] Tap the map link on a phone. Verify the entrance and branch, not just the street.
- [ ] Tap the phone number and check the dialer shows the correct number. Cancel before calling.

## 3. Does the reservation button tell the truth?

| Setup | What to test | Safe wording |
| --- | --- | --- |
| Phone only | The dialer opens with the correct branch number. | Call to book |
| Booking service | The link opens the right venue and location. Stop before booking. | Check availability |
| Inquiry form | In an approved test environment, confirm receipt and test a failed submission. | Request a table |
| Static mockup | Disable submission and show the preview notice before any fields. | Preview only: no reservation will be made |

- [ ] Never show “Table confirmed” just because the browser accepted a form.
- [ ] Test keyboard navigation and visible focus. Make sure a sticky menu doesn't cover inputs or error messages.
- [ ] If the booking provider is unavailable, can guests still find the restaurant's phone number?

## 4. Leave a handover note

Copy this into the project record. Mark anything you could not verify as **not tested**.

```text
Branch / URL:
Test date, device and browser:
Menu version approved by:
Next holiday-hours update and owner:
Booking method and last step verified:
Outstanding issue / owner / due date:
```

**Example (fictional):** The booking link opened the downtown branch on a phone. No booking was submitted. The owner still needs to confirm the holiday kitchen hours before publication.

## Starting from scratch?

This checklist is free. We also sell an optional [restaurant and café website template on Gumroad](https://reinyo.gumroad.com/l/fsdrxn?utm_source=github&utm_medium=referral&utm_campaign=restaurant_handoff) for **US$12 once**. It includes editable HTML and CSS. Hosting, reservation processing and a booking service are not included. If you already have a site, use the checks above without buying anything.

[Back to the full launch and handover checklist](website-launch-handover-checklist.md)
