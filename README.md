AI Receptionist — VAPI + n8n Automation
An AI-powered hotel receptionist built with VAPI and n8n that handles guest reservations entirely over the phone with no human required.

WHAT IT DOES
Guests can call in and speak to an AI voice agent that can check room availability by date and room type, create a new reservation and send a confirmation email, find an existing reservation by confirmation number or guest name, modify a reservation such as room type or dates, and cancel a reservation while confirming the refund timeline.

TECH STACK
VAPI handles the AI voice agent including speech to text, the language model, and text to speech. n8n handles all workflow automation in the backend. Google Sheets is used as the guest reservations database. Gmail is used to send confirmation and modification emails. Deepgram handles speech transcription using the Nova-3 model.

HOW IT WORKS
A guest calls in and speaks to the VAPI voice agent. The agent triggers a tool call which is sent as a webhook to n8n. A Switch node in n8n routes the request based on which function was called. Depending on the function, n8n either queries, appends, or updates a row in Google Sheets and sends an email if needed. The result is sent back to VAPI as a webhook response and the guest hears the outcome.

VOICE AGENT FUNCTIONS
checkAvailability checks if a room type is free for the requested dates. createReservation books the room and sends a confirmation email to the guest. findReservation looks up a booking using a confirmation number or guest name. modifyReservation updates the dates or room type and sends a modified itinerary email. Cancel reservation cancels the booking and updates the status in the sheet.

GOOGLE SHEETS STRUCTURE
The reservations spreadsheet uses the following columns: Confirmation Number which is auto generated, Guest Name, Email, Phone, Check-in Date, Check-out Date, Room Type, Number of Adults, Number of Children, Rate Type, Total Price, Status which is either Active or Cancelled, Created Date, Modified Date, and Cancellation Date.

EMAIL NOTIFICATIONS
When a booking is created the guest receives an HTML confirmation email with all stay details including confirmation number, check-in and check-out times, room type, and total price. When a reservation is modified the guest receives an updated itinerary email.

SETUP
You will need a VAPI account with a voice assistant configured, an n8n instance either cloud or self-hosted, a Google account with Google Sheets and Gmail API access, and Gmail OAuth2 credentials set up in n8n.
To set it up, import the file ai_receptionist-vapi.json into n8n using the Import from File option. Then connect your Google Sheets OAuth2 account and point it to your reservations spreadsheet. Connect your Gmail OAuth2 account for sending emails. In your VAPI assistant settings set the n8n webhook URL as the server URL. Activate the workflow in n8n and test it using VAPI's test interface to verify each function works correctly.

FILES
ai_receptionist-vapi.json is the n8n workflow export which you import into n8n. README.md is this documentation file.
