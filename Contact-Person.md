# Contact Person

## Welcome screen

Welcome screen is visible after user successfully login into system. This page serves as some kind of dashboard for, there are few things which can be displayed to user according to privileges, list of these things is written below.

<kbd>![Welcome](https://rawgithub.com/CatUnicornKiller/user-doc/master/welcome-screen/welcome.png)</kbd>

### News
* _Who can see this_: Contact Person and higher, Incoming
* _Path_: **Menu** -> **Homepage**

News are short messages from officers to another users of system and can be used for all kinds of notices. These notices are active and visible only for month starting from its release date. News are visible for all users in system, not only users from particular faculty! For purposes of faculty news another mechanism or service should be used.

News can be added only by users with _LEO_ privileges or higher. This can be done through **Add News** button on welcome screen. Deletion of news is also possible and again it can be done only with _LEO_ privileges or higher. For purposes of deletion there is **trash** button on each news card.

<kbd>![Add News](https://rawgithub.com/CatUnicornKiller/user-doc/master/welcome-screen/add-news.png)</kbd>

### Random event images
* _Who can see this_: Contact Person and higher, Incoming
* _Path_: **Menu** -> **Homepage**

Section which show some randomly chosen images from events which was organized through **CUK** system.

### CUK statistics
* _Who can see this_: Contact Person and higher, Incoming
* _Path_: **Menu** -> **Homepage**

Some kind of statistics and interesting information with few numbers relevant to **CUK** and that particular instance of this system.

## Contact Persons

### Introduction
* _Path_: **Menu** -> **CP Section** -> **CP Introduction**

### CP profile
* _Path_: **Menu** -> **CP Section** -> **My Profile**

## CP Tasks

### Tasks overview
* _Path_: **Menu** -> **CP Section** -> **My Tasks**

### Tasks detail
* _Path_: **Menu** -> **CP Section** -> **My Tasks** -> click on desired **incoming tasks detail**

## Events

Events are trips or meetings organized by officers on which incomings can signup and eventually take part in them. Events can be public or faculty-private, users usually can see only those which belongs to their faculty or are public. Incomings are able to signup for events and even pay for them using integrated payment gateway.

### Events calendar
* _Who can see this_: Contact Person and higher, Incoming
* _Path for officers_: **Menu** -> **Events** -> **Events calendar**
* _Path for incomings_: **Menu** -> **Events**

In there you can see all possible events which are suitable for you if they match given filtering options. Events are displayed in some sort of cards which should give you overall picture about particular event. Details about events can be displayed after clicking on _Event Details_ link.

### Add event
* _Who can see this_: Contact Person and higher
* _Path_: **Menu** -> **Events** -> **Add Event**

All Contact Persons can create events, public ones or faculty-private ones. These events are then visible in events calendar to suitable users. During creation there are few details which should be given. _Event name_ is human readable identifier of trip. _Start date and time_ and _End date and time_ are rough date and time expectation of event. Interesting field is _Signup deadline_ this date is maximal timepoint from which event is sealed and incomings cannot signup for it. Quite important is _Price_ value, this indicates amount of money which incomings will pay using payment gateway. _Capacity_ value stands for maximum number of signup incomings. Uploaded image _Event logo_ will be visible in events calendar.

### Event profile
* _Who can see this_: Contact Person and higher, Incoming
* _Path for officers_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event**
* _Path for incomings_: **Menu** -> **Events** -> click on desired **event**

All possible detail about event which organizer gave during event creation are visible here. Plus author and other suitable officers can upload images which are related to event, get to modification page or even delete event from here. At the bottom of event detail there is table of participant in where all signup incomings are displayed.

### Modify event
* _Who can see this_: Contact Person and higher
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **Modify event** button

CP which created event can of course modify it, this privilege is also given to LEOs and LOREs of faculty where event was created and then to NEO Assistans and users with higher privileges. All form fields in editation form are same as for add event form, therefore no further description is needed. If you want to upload images to event, this can done through _drag 'n drop_ field on event detail page. Note that event cannot be private in sense of nobody can see it, only faculty-private and public events are allowed.

### Delete event
* _Who can see this_: Contact Person and higher
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **Delete event** button

For this action same access rules are set as for event modification. Therefore there is only limited number of users who can do this. After triggering deletion there is no way back, this action is irreversible (from the perspective of user).

### Upload event image
* _Who can see this_: Contact Person and higher
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> drag 'n drop image on **upload area**

Works like expected, after uploading images they should appear in images list and be visible to every person who can view particular event. There is limit on uploaded files and limit of file size which are set by **CUK** administrator in web application configuration, recommended value is 20 for image count and 5MB for filesize, but this values can be further extended in case of need.

### Delete event image
* _Who can see this_: Contact Person and higher
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **trash** button above desired image

This action will delete image from particular event and causes release of one image slot. Note that this operation cannot be undone.

### Add Coorganizer
* _Who can see this_: Contact Person and higher
* _Path_: **Menu** -> **Events** -> **Events calendar** -> click on desired **event** -> click on **Add coorganizer** link

Event can have more organizer, there is only one main organizer but there can be up to two coorganizers which are helping with event. Only main organizer/author of event can add another coorganizers. In the list displayed on add coorganizer page select the one which helps you with event and then just confirm your choise.

### Delete Coorganizer
* _Who can see this_: Contact Person and higher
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
