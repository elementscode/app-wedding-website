![Wedding Website: Totals for invited, attending, declined and waiting guests, with meal counts, dietary notes and song requests.](.github/wedding-website.png)

# Wedding Website

An open source wedding website for a couple and their guests, with a countdown, RSVPs by invite code, a guest list and an RSVP tracker. Use the wedding website as it is, or ask an AI agent such as Claude Code for each change your wedding needs.

**[Run the wedding website on your machine](https://elements.dev/apps/wedding-website)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Public site.** Guests see the couple's names, the date, a countdown, the story, the schedule, travel details, hotels and a photo gallery.
- **RSVP by code.** A guest enters the invite code from the invitation, answers for each person in the party and chooses a meal. Guests can add a dietary note, a song request and a message.
- **Confirmation email.** Each party gets a confirmation email at the address given on the RSVP form.
- **RSVP tracker.** The couple see how many guests are attending, declined and waiting, the meal counts, dietary notes, song requests and every reply. The couple can export the replies as a CSV file.
- **Guest list.** The couple add parties one at a time or import them from a CSV file. Each party gets its own invite code and a link to copy.
- **Site editor.** The couple edit the story, schedule, travel and hotels, and upload photos, caption them, reorder them and choose the cover photo.

## Elements

You continue building the wedding website with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This wedding website is built with these parts of Elements:

- **Sign-in and sessions.** The couple sign in to see the tracker, the guest list and the site editor. Guests need only an invite code.
- **Channels.** A channel sends each new RSVP to the couple's tracker, so the counts change while the couple have the page open.
- **RPC functions.** The browser calls server functions directly, such as the function that saves a party's RSVP and the function that imports the guest CSV file.
- **Email.** The RSVP confirmation email.
- **File uploads.** The couple upload photos, and the site serves them in the gallery.
- **Migrations.** SQL files define the tables and the sample wedding, and the build applies each file.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
