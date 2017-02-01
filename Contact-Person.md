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

### Tasks overview

* _Path_: **Menu** -> **CP Section** -> **My Tasks**

### Tasks detail

* _Path_: **Menu** -> **CP Section** -> **My Tasks** -> click on desired **incoming tasks detail**

## Events

Events are trips or meetings organized by officers on which incomings can signup and eventually take part in them. Events can be public or faculty-private, users usually can see only those which belongs to their faculty or are public. Incomings are able to signup for events and even pay for them using integrated payment gateway.

### Events calendar
* _Path_: **Menu** -> **Events** -> **Events calendar**

In there you can see all possible events which are suitable for you if they match given filtering options. Events are displayed in some sort of cards which should give you overall picture about particular event. Details about events can be displayed after clicking on _Event Details_ link.

### Add event
* _Path_: **Menu** -> **Events** -> **Add Event**

All Contact Persons can create events, public ones or faculty-private ones. These events are then visible in events calendar to suitable users. During creation there are few details which should be given. _Event name_ is human readable identifier of trip. _Start date and time_ and _End date and time_ are rough date and time expectation of event. Interesting field is _Signup deadline_ this date is maximal timepoint from which event is sealed and incomings cannot signup for it. Quite important is _Price_ value, this indicates amount of money which incomings will pay using payment gateway. _Capacity_ value stands for maximum number of signup incomings. Uploaded image _Event logo_ will be visible in events calendar.

### Event profile
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event**

All possible detail about event which organizer gave during event creation are visible here. Plus author and other suitable officers can upload images which are related to event, get to modification page or even delete event from here. At the bottom of event detail there is table of participant in where all signup incomings are displayed.

### Modify event
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **Modify event** button

CP which created event can of course modify it, this privilege is also given to LEOs and LOREs of faculty where event was created and then to NEO Assistans and users with higher privileges. All form fields in editation form are same as for add event form, therefore no further description is needed. If you want to upload images to event, this can done through _drag 'n drop_ field on event detail page. Note that event cannot be private in sense of nobody can see it, only faculty-private and public events are allowed.

### Delete event
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **Delete event** button

For this action same access rules are set as for event modification. Therefore there is only limited number of users who can do this. After triggering deletion there is no way back, this action is irreversible (from the perspective of user).

### Upload event image
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> drag 'n drop image on **upload area**

Works like expected, after uploading images they should appear in images list and be visible to every person who can view particular event. There is limit on uploaded files and limit of file size which are set by **CUK** administrator in web application configuration, recommended value is 20 for image count and 5MB for filesize, but this values can be further extended in case of need.

### Delete event image
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **trash** button above desired image

This action will delete image from particular event and causes release of one image slot. Note that this operation cannot be undone.

### Add Coorganizer
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **Add coorganizer** link

Event can have more organizer, there is only one main organizer but there can be up to two coorganizers which are helping with event. Only main organizer/author of event can add another coorganizers. In the list displayed on add coorganizer page select the one which helps you with event and then just confirm your choise.

### Delete Coorganizer
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **trash** button near desired coorganizer

Again as for adding coorganizer also in this case only main author of event can delete another coorganizers from event. This action is irreversible but can be redo by readding the same person as coorganizer again.

### Generate participants table
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **Generate participants table** link under list of participants

Generation of participants table is allowed only to author of event and then to his/hers commanding officers. Participants table reflects list of participants which is visible at event detail page and adds some information to it. After clicking on generate table link your browser should prompt you to download XLSX table file.

## Incomings

### Incoming profile
* _Path_: **Menu** -> **Incomings Management** -> **Registered Incomings** -> click on desired **incoming** in list

### Hosting IFMSA hierarchy
* _Path_: **Menu** -> **Incomings Management** -> **IFMSA Hierarchy**
