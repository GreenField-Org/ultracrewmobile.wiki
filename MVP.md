## User Flows

### Log In

A user logs into the application by providing an username/password and sees a section of active races if there is one currently started along with a list of upcoming and completed races.  Navigation should have a home button to take to the Home Screen, a profile button to go to the persons profile where they can change their information, an add button where you can add a race.

### Sign Up 

A user is provided a walk-through form to collect the required and optional information.  On submit, the user is created in the database and taken to the home page which shows a message to add their first race to begin.

### Create a Race

A user logs into account and selects ```Add a Race``` either with the navigation button or screen option if they have no races. The User is presented with a form with race information. When the user hits the submit button, the race record is added to the database and the user is provided a toast message of the ```race being successfully added```. 

- _Should the user be taken back to the Home Screen here or given an option to return home or create another race?_
- _(If user knows the link to the race site, they can enter it here.  We may be able to get an image off the site to use depending on what is available SEO)_

### Create an Aid Station

A user logs into account and navigates to a race. The race profile screen will have an option to ```add an aid station``` if others already exist or if no aid stations have been provided. The user selects the ```add an aid station``` button and is taken to a form to fill out the aid station information.  When the user selects submit, the aid station record is added to the database and the user is taken back to the race profile screen showing the new aid station.

- _How should you handle looped races ie. tracks where there is not a designated aid station mile mark?_
- _Aid stations shouldn't be added to a race that has been completed or is in progress._

### Starting a race

User logs into account and is taken to the Home Screen. The Home Screen will have an active section with a race in it that has been started or has a race date that matches the current date. The user selects that race card and is taken to a screen with a button to start the race.  When the button is selected, the race record is updated and the user is taken to the Race profile page.  The Profile page shows an indication the race has been started.

- _Do we need an additional table here to handle start and stop of the race or just update the race record?_
- There should only be one active race allowed
- Manual Start 
- Linking to the chipped integration through the race form?

### Crew member at Aid Station

### Finishing a Race

### Review Completed Race Data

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

We will be using neobrutalism for the design of the application.  We need to research to see if we can utilize some thing like [Neobrutalism Components](https://neobrutalism-components.vercel.app) within react native. 

To achieve faster dev time and a quicker product launch we should use a component library so we are not spending too much time developing the components of the applicaiton.

For a cleaner look we could look at using the [RNUI Component Library](https://wix.github.io/react-native-ui-lib/) and theme it. 