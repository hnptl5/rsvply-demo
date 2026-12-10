# RSVPly demo

A clickable demo of a small-team event RSVP manager:

- **Owner** invites organizers, sees every event and every guest, by event and by organizer.
- **Organizers** create events (capacity, waitlist, RSVP deadline, custom questions) and manage their own guest lists: check-in, edit, cancel, copy as CSV, QR code.
- **Guests** RSVP from a shareable link (Going / Maybe / Can't go, extra guests, answers) and can change their RSVP later.
- **Guest photos**: guests can upload a photo from the link (optional, required or off per event). Organizers and the owner see photos in the guest list and on a full-screen **photo wall** with a slideshow, for a welcome screen at the event.

## Run it

It is a single self-contained file. Open `index.html` in a browser, or serve the folder:

```
python -m http.server 5173
```

then open http://localhost:5173.

## Notes

- Sample data only. Everything is saved in the viewer's browser (`localStorage`); "Reset demo" restores the starting data.
- No backend yet: invite emails are simulated, and RSVP links only work in the same browser.
- `replica/` holds the product recon (screens, flows, data model, feature list) used to plan the build.
