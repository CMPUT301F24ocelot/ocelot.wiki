# Event

## EventActivity
|Responsibilities| Collaborators |
|:---|:---|
|Display event details (description, date, location, and poster).|EventController|
|Allow entrants to join or leave the event waiting list. | EntrantActivity |
| Display a QR code that allows scanning for event sign-up. | EventEditActivity |
|Provide a button to navigate to eventEditActivity for editing the event (for organizers). | QR Code |

## EventController
|Responsibilities| Collaborators |
|:---|:---|
|Handle the logic for creating and managing events | EventActivity |
|Fetch event details from EventDB and pass them to EventActivity | EventDB |
|Manage the waiting list (add/remove entrants) and send updates to EventDB | EntrantController |
|Randomly select entrants for the lottery and notify them via NotificationController | NotificationController |
|Handle event edits and update the database via EventDB | |
|Check for geolocation restrictions (if applicable) | |

## EventEditActivity
|Responsibilities| Collaborators |
|:---|:---|
|Allow organizers to edit event details (title, description, date, capacity, etc.).| EventController |
|Allow organizers to upload or update event posters| EventDB |
|Allow organizers to enable/disable geolocation requirements||
|Provide a button to delete an event||

## EventDB
|Responsibilities| Collaborators |
|:---|:---|
|Store event data such as title, description, location, capacity, and waiting list | EventController |
|Save, update, and delete event information in Firebase Firestore | Firebase Firestore |
|Retrieve the list of entrants and their geolocation (if required) from Firebase ||
|Manage event capacity (limit the number of entrants if set by the organizer)||
|Store the event poster image||

***

# Entrant

## EntrantActivity
|Responsibilities| Collaborators |
|:---|:---|
| Display entrant’s profile information | EntrantController |
| Show the list of events the entrant has joined | EventActivity |
| Allow the entrant to view details about events they have joined | NotificationActivity |
| Provide options to edit profile or upload profile picture ||
| Display notifications to the entrant (lottery results, new event invites, etc.)||

## EntrantController
|Responsibilities| Collaborators |
|:---|:---|
|Manage the entrant’s profile (name, email, profile picture).| EntrantActivity |
|Fetch entrant details from EntrantDB and pass them to EntrantActivity| EntrantDB |
|Handle logic for joining or leaving events by interacting with EventController| EventController |
|Update entrant information (profile edits) and send the changes to EntrantDB| NotificationController |
|Manage the process of receiving and processing notifications||

## EntrantDB
|Responsibilities| Collaborators |
|:---|:---|
| Store entrant data, including profile information, events joined, and notification preferences | EntrantController |
| Save and update profile pictures in Firebase Firestore | Firebase Firestore |
| Retrieve data related to entrants’ participation in events ||
| Store the entrant’s notification preferences (opt-in/opt-out) ||

***

# Organizer


