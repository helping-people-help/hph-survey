# HPH single-webinar feedback survey template

Use `review.html` for a safe, non-collecting starting point. Clone to a new event directory; do not distribute the placeholder URL. In `CONFIG.surveys`, assign a unique route key, survey ID and webinar ID; set the host, title, date/time and version. Keep HPH branding and the three default offerings (Pro Bono Coaching Session, AI Opportunities Audit, AI Risk Assessment). Keep the host name out of shared copy; the host identifier renders in the opening webinar header only.

## Event launch checklist
1. Copy the review HTML to the event folder as `review.html` and `index.html`. Preserve the review environment and blank endpoint for the first file.
2. Create a separate private response workbook and isolated Apps Script deployment. Never point a new event at the Beyond Homeless or Hellman response endpoint. Configure the new endpoint to validate that event’s IDs and version, the optional per-service email consent, and the service keys `officeHours`, `audit`, `risk`. Map them distinctly into Responses, Contacts and Reporting. Do not repurpose any legacy data field.
3. In production `index.html` only, set `CONFIG.environment` to `production` and the verified endpoint. Ensure dates and consent version agree with the server and event workbook. Keep the review toolbar hidden in production.
4. Review all three flows: no lead/anonymous, yes or more with shared email, intentionally distinct email, decline/withdrawal, validation, retry and revision/idempotency. Verify actual writes and remove only identified synthetic test data. Confirm mobile appearance and calendar link.
5. Publish the event directory, confirm the final public URL, create a QR code for that exact production URL, and hand link + QR to the organizer only after content approval. A HubSpot email or landing page may link to the HPH survey without sharing the private response workbook.

The 20-minute calendar booking uses the stable coaching event URL, without calendar-month query parameters. Hellman’s separate sponsored webinar flow and booking durations remain unchanged.
