## User Flows

### Log In

A user logs into the application by providing an username/password and sees a section of active races if there is one currently started along with a list of upcoming and completed races.  Navigation should have a home button to take to the Home Screen, a profile button to go to the persons profile where they can change their information, an add button where you can add a race.

### Sign Up 

A user is provided a walk-through form to collect the required and optional information.  On submit, the user is created in the database and taken to the home page which shows a message to add their first race to begin.

### Create a race checklist

A user can create a checklist which they would be able to use prior to a race to make sure all materials needed are accountable.  

Add the additional links (either in the app or on the web):

- [Ultra. Crew Playbook](https://www.trailrunnermag.com/training/trail-tips-training/100-miles-the-ultra-crew-playbook/)
- [Crewing an Ultramarathon - A complete Guide](https://ultraversesupplements.com/crewing-an-ultramarathon)

### Create a Race

A user logs into account and selects ```Add a Race``` either with the navigation button or screen option if they have no races. The User is presented with a form with race information. When the user hits the submit button, the race record is added to the database and the user is provided a toast message of the ```race being successfully added```. 

- _Should the user be taken back to the Home Screen here or given an option to return home or create another race?_
- _(If user knows the link to the race site, they can enter it here.  We may be able to get an image off the site to use depending on what is available SEO)_

### Create an Aid Station

A user logs into account and navigates to a race. The race profile screen will have an option to ```add an aid station``` if others already exist or if no aid stations have been provided. The user selects the ```add an aid station``` button and is taken to a form to fill out the aid station information.  When the user selects submit, the aid station record is added to the database and the user is taken back to the race profile screen showing the new aid station.

- _How should you handle looped races ie. tracks where there is not a designated aid station mile mark?  Adding the mile mark here will solve this issue. _
- _Aid stations can be added to a race that has been completed or is in progress._

### Starting a race

User logs into account and is taken to the Home Screen. The Home Screen will have an active section with a race in it that has been started or has a race date that matches the current date. The user selects that race card and is taken to a screen with an input field to start the race with the actual race start time.  When the submit button is selected, the race record is updated and the user is taken to the Race profile page.  The Profile page shows an indication the race has been started with a button to finish the race.

- _Do we need an additional table here to handle start and stop of the race or just update the race record?_
- There should only be one active race allowed
- Manual Start 
- Linking to the chipped integration through the race form?

### Crew member at Aid Station
A user logs into the application and navigates to the active race. From the race profile screen, the user selects an aid station for the list of aid stations. The user is taken to the aid station update form.  The time entered is automatically populated but is editable for situations where the application is being filled out after events at the aid station. The user fills in all the information they have collected from the runner. The user enters the time the runner leave the aid station and selects submit.  On Submit the record is updated and the aid station is marked as completed. 

- how much water they drank
- estimate of calories eaten (better solution for this in future release)
- what is their mood
- did they use the bathroom and what was it (make this fun since it is not fun talking about.)
- any soreness or pain
- a note for any additional information 
- Completed aid stations should not be editable.

### Finishing a Race

The user logs in and from the Home Screen is taken to the race profile page. The user selects the finish race button and is prompted to enter the time.  This time is pre populated with the current time stamp but is editable so the user can put in a time if different. The user submits, the data base is updated and the user is shown a message with confetti on the completion of the race.

- For either other members or the runner associated with the race, once a race has been completed they get the confetti displayed when they log if for the first time after the race has been completed. _(should this just be for the runner?)_

### Review Completed Race Data

The user logs in and selects a completed race from the home screen.  The user should now see a data related to the completed race.

- a chart which reflects the time of the race by their speed.
- a chart showing the length of time at each aid station. 
- a chart of their mood through out the race. 
- a chart of their calorie consumption. 
- a chart of their water intake.
- instructions to review the data on the web dashboard 

## Database 

Destroy the current DB in MongoDB in favor of Supabase.  We are looking to utilize the tool so we do not need to create an api layer.  Both the application and the Web would be able to access the data through their APIs. 

- A user can have multiple races. 
- A user can have only one tier.
- A race can have multiple users (runners and crew).
- A race can have only one type.
- A race can have multiple aid stations.
- An aid station can have only one race.

<img width="659" alt="image" src="https://github.com/GreenField-Org/ultracrewmobile/assets/16470877/fc9d1d99-2273-4083-9ba4-332cdae4f066">


## UI 

To achieve faster dev time and a quicker product launch we should use a component library so we are not spending too much time developing the components of the applicaiton.

We will be using neobrutalism for the design of the application. It feels a lot more fun and appropriate for the audience. We should utilize the [Neobrutalism Components](https://neobrutalism-components.vercel.app) to create the components needed in react native. 

For a cleaner look we could look at using the [RNUI Component Library](https://wix.github.io/react-native-ui-lib/) and theme it. 