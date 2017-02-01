# Contact Person

Corresponds to _Contact Person_ in IFMSA organization hierarchy and as such it is quite a base role for officers. Contact Persons are mainly able to create and manage events for incomings and view some of the relative data.

## Welcome Screen

Welcome screen is visible after you successfully login into system. This page serves as some kind of dashboard for, there are few things which can be displayed, list of these things is written below.

<kbd>![Welcome](https://rawgithub.com/CatUnicornKiller/user-doc/master/welcome-screen/welcome.png)</kbd>

- **News** are short messages from officers to another all users of system and can be used for all kinds of notices. These notices are active and visible only for month starting from its release date. News are visible for all users in system, not only users from particular faculty! For purposes of faculty news another mechanism or service should be used.
- **Events photos** is section which show some randomly chosen images from events which was organized through **CUK** system.
- **CUK statistics** is some kind of statistics and interesting information with few numbers relevant to **CUK** and that particular instance of this system.

## Introduction

Introduction to your Contact Person role can be found in `CP Section` under `CP Introduction` link. On the corresponding page you can find text written by your commanding officers which should contain all information about your clerkship as Contact Person.

## Profile

Your Contact Person profile is located in `CP Section` under `My Profile` link. If you visit this page you will see your profile containing information and details about your work as Contact Person.

First there is some summary of your user account and right after that in *List of Incomings* section you can find incomings which were assigned to you. Every item in the list is collapsible and in the revealed details there is link to the PDF which contains information about particular incoming. In addition there is also link to task manager concerning particular incoming which will be described later on.

Under the list of incomings there are *List of Events* and *List of Coorganized Events*. The first one displays events which were organized directly by you and the second one evets in which you were set as coorganizer. In both tables the last column is named *Points* and it represents number of points which were assigned to you for the particular event. Further details about events can be displayed by clicking on event names.

## CP Tasks

Set of tasks can be bounded with some particular incoming assigned to Contact Person. It is a list of things you should do during your work as Contact Person. This list can be different for every incoming of yours and is defined by your commanding officers.

Overview of all tasks can be found in `CP Section` under `My Tasks` link. This will lead you to page with the list of all yours incomings with the information about how many tasks you finished and the overall number of tasks. Details about particular incoming can be viewed after clicking on the name or photo.

On the tasks detail page there is short profile information about incoming and then set of tasks assigned to you. You can finish task with switching checkbox near the header, finished tasks will have there a tick sign. After successful editation of finished or unfinished tasks do not forget to persist data by clicking on `Save` button.

## Events

Events are trips or meetings organized by officers on which incomings can signup and eventually take part in them. Events can be public or faculty-private and incomings usually can see only those which belongs to their faculty or are public. Incomings are able to signup for events and even pay for them using integrated payment gateway.

Calendar which contains all events can be found in `Events` section under `Events calendar` link. This will lead you to page where you can see all possible events which are suitable for you, if they match given filtering options. Events are displayed in cards which should give you overall picture about particular event. Details about events can be displayed after clicking on `Event Details` link.

All possible detail about event which organizer gave during event creation are then visible here. Additionally author and other suitable officers can upload images which are related to event, get to modification page or even delete event from here. At the bottom of event detail there is table of participant in where all signup incomings are displayed.

### Add Event

Events can be added through `Events` section and `Add Event` link which will redirect you to the form. All Contact Persons can create events, public ones or faculty-private ones. These events are then visible in events calendar to suitable users. During creation there are few details which should be given. _Event name_ is human readable identifier of trip. _Start date and time_ and _End date and time_ are rough date and time expectation of event. Interesting field is _Signup deadline_ this date is maximal timepoint from which event is sealed and incomings cannot signup for it. Quite important is _Price_ value, this indicates amount of money which incomings will pay using payment gateway. _Capacity_ value stands for maximum number of signup incomings. Uploaded image _Event logo_ will be visible in events calendar.

### Modify or Delete Event

CP which created event can of course modify it, this privilege is also given to LEOs and LOREs of faculty where event was created and then to NEO Assistans and users with higher privileges. To modify particular event just go to its details page and hit `Modify Event` button at the bottom of the page. All form fields in editation form are same as for add event form, therefore no further description is needed. If you want to upload images to event, this can done through _drag 'n drop_ field on event detail page. Note that event cannot be private in sense of nobody can see it, only faculty-private and public events are allowed.

As for modification, event have to be deleted through event details page where there is `Delete Event` button. For this action same access rules are configured as for event modification. Therefore there is only limited number of users who can do this. After triggering deletion there is no way back, this action is irreversible from the perspective of normal user.

### Upload and Delete Event Image

Images to particular event can be uploaded on event details page. There is clickable _drag 'n drop_ area to which desirable images can be dropped. Uploading works like expected, after uploading images they should appear in images list and be visible to every person who can view particular event. There is limit on uploaded files and limit of file size which are set by **CUK** administrator in web application configuration, recommended value is 20 for image count and 5MB for filesize, but this values can be further extended in case of need.

Deletion of uploaded images is of course also possible. At the right top of every image in images list on event details page there should be `trash` button. After clicking on it, particular image should be deleted and one image slot should be released. Note that this operation cannot be undone.

### Manage Coorganizers

Event can have more organizers, there is only one main organizer but there can be up to two coorganizers which are helping with event. Only main organizer/author of event can add another coorganizers. This is done through `Add Coorganizer` link on the event details page. In the displayed list on add coorganizer page select the one which helps you with event and then just confirm your choice with `Add Coorganizer` button.

If coorganizers can be added they can also be deleted. Again as for adding coorganizer, only main author of event can delete another coorganizers from event. And it can be done on event details page where all coorganizers should have a `trash` image next to them. By clicking on this image coorganizer will be deleted from the event.

### Generate Participants Table

Generation of participants table is allowed only to author of event and then to the commanding officers. Generation button is located under *Participants* list on event details page and is named `Generate Participants Table`. Generated participants table reflects list of participants which is visible at event detail page and adds some more information to it. After clicking on generate table link your browser should prompt you to download XLSX table file.
