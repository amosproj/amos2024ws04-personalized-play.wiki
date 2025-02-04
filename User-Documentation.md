# 📖 User Documentation

Welcome to the MUMBI User Documentation! This guide walks you through all the end-user flows and features, helping you understand how to make the most of MUMBI’s capabilities. Each section includes step-by-step instructions and wireframes for a visual reference.

## Install the MUMBI App
The app is currently in development and not yet available for public download. Stay tuned for updates! 🚧

## Sign In & Sign Up

When you open the Mumbi app, you’ll be greeted with the Sign-In screen.

Steps to Sign In:
- Enter your registered email address.
- Type in your password.
- (Optional) Tap the eye icon to view your password.
- Tap Sign In to access your account.
- You can also sign in using Google by tapping on the "Sign in with Google" button.

**New User?** If you don’t have an account, tap Sign Up to create one.

Steps to Sign Up:

- Enter your email address.
- Create a secure password.
- Confirm your password by re-entering it.
- Tap Sign Up to register.

**Welcome to Mumbi!** Once you sign up, the app will greet you with a welcome screen.

Options Available:

- Get Started: Tapping this begins the onboarding process, where you will answer questions to personalize the app’s recommendations.
- Skip: If you prefer to set up later, you can tap Skip to go straight to the home screen.

<div>
<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/register/sign-in-screen.jpg" width="300" height="600"/>
<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/register/sign-up-screen.jpg" width="300" height="600"/>
<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/register/welcome-screen.jpg" width="300" height="600"/>
</div>

## Onboarding

The onboarding process helps tailor the Mumbi experience based on your family’s needs.

### Step 1: Enter Your Name

The app will ask for your name to personalize the experience. Enter your name in the provided field and tap the Next button.

### Step 2: Number of Kids

The app will prompt you to enter the number of children for whom you want to personalize the play experience. Enter the number and tap Next to proceed.

### Step 3: Enter Child’s Details

For each child, you will be asked to provide:

- Name
- Age in months
- Biological sex (select from male, female, or non-binary)
- Once entered, proceed to the next step.
- Any health considerations for your child. If you select Yes, a modal will open with a list of health concerns to choose from.

<div>
<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-name-input.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-nr-of-kids-input.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-kid-details-input.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-kid-details-health-issues-modal.jpg" width="300" height="600"/>
</div>

### Step 4: Select Available Playtime

The app will ask how much time you can dedicate to play today. Use the slider to select a time between 5 minutes and 30+ minutes. If you select 30+ minutes, a modal appears explaining that longer play sessions will include additional steps and extensions to enhance engagement.

### Step 5: Set Your Energy Level

The app will ask how you are feeling today in terms of energy. A battery icon represents your current energy level. Use the slider to adjust from low energy (empty battery) to high energy (full battery). This input helps the AI tailor activities based on your current energy state.

### Step 6: Select Activity Type

The app asks whether you’d like to engage in chores or free play. Select either Chores (represented by a cooking pot icon) or Play (represented by a game controller icon). If you tap the info icon (ℹ️), you may receive additional details about activity types. If you choose Chores, a modal appears prompting you to select a specific type of chore.


<div>
<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-available-time-input-slider.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-available-time-input-slider-info.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-energy-level-slider.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-type-of-activity-selection.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-type-of-chore-selection.jpg" width="300" height="600"/>

</div>

### Step 7: Capture or Upload an Image

The app prompts you to upload a photo of available items that could be used for the selected activity. Two options:

- Take Picture: Opens the camera to snap a new photo.
- Select from Gallery: Allows you to upload an existing image.

Once uploaded, the app begins processing the image. After selecting or capturing an image, a loading screen appears. This step may take a few moments as the AI analyzes the image.

### Step 8: Reviewing Detected Items

Once the image is processed, the app identifies and lists the items it detected. The detected items appear as a list (e.g., spoon, pudding, cup). If needed, you can modify the detected items: 

- Tap the edit icon to open the Edit Items screen.
- Remove items by tapping the red "X" next to them.
- Add missing items by entering them in the Add Item field and tapping Add Item.

### Step 9: Select Skills to Be Integrated

The final step in the onboarding process allows you to select the skills you’d like to focus on during activities. You can select one or multiple skills based on your child’s development goals. Tap Save to finalize your selections and complete the onboarding process.

<div>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-take-picture.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-loading-screen.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-items-detected.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-items-detected-edit.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/onboarding/onboarding-skills-selections.jpg" width="300" height="600"/>

</div>


## Playtime Activities

### Overview

After completing the onboarding process, users are guided through structured playtime activities that are tailored to their available time, energy level, selected activity type (chores or play), and uploaded items. The app provides step-by-step instructions to facilitate interactive and engaging experiences for children.

### Activity Steps

Each playtime activity consists of multiple steps. Users can navigate through these steps using the following controls:

- Play Button: Moves forward through the activity steps.
- Back Button: Returns to the previous step.
- Pause Button: Pauses the activity.
- Terminate Activity (Red Button): Ends the activity and returns to the home screen.
- Regenerate Activity Button: Generates a new activity based on the same user inputs.

### Feedback and Favorites

After completing the activity, users are prompted to provide feedback:

- Like/Dislike Options: Users can indicate whether they enjoyed the activity.
- Custom Feedback: Users can enter a personalized message.
- Save to Favorites: Allows users to store the activity for future reference.

Navigation Buttons in the feedback screen:

- Home Icon: Returns to the home screen.
- Brain Icon (Future Development): Will provide scientific insights behind the activity.


<div>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/playtime/playtime-step-1.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/playtime/playtime-step-last.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/playtime/playtime-feedback-screen.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/playtime/playtime-feedback-custom.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/playtime/playtime-feedback-submit.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/playtime/playtime-favorites.jpg" width="300" height="600"/>

</div>

## Inside the app

### Home Screen

**Description:** The home screen serves as the central hub where users can quickly start a new playtime activity or access their favorite activities.

**Features**

- "Wanna Play?" Button: Initiates the playtime activity selection process.
- Favorites Section: Displays the most recently added activities marked as favorites.
- Navigation Options: Access profile, history, and all favorites.

### Profile Screen

**Description:** The profile screen allows users to manage their details and children’s information, ensuring the app provides age-appropriate and tailored activity recommendations.

**Features**

- User Details: Displays username and email.
-Kids Information: Lists registered children with details such as: Name, Age in months, Biological sex and Health considerations
- Edit/Add Kid Information: Users can update or add new children’s details.
- Logout Option: Allows users to exit the application.

### History & Favorites Screen

**Description:** This section enables users to review past activities and access saved favorites.

**Features**

- History Tab: Shows all previously completed activities.
- Favorites Tab: Lists all user-marked favorite activities for quick access.
- Replay Activities: Users can reinitiate past or favorite activities.

**Icons & Actions:**

- Heart Icon: Indicates an activity is saved to favorites.
- Replay Icon: Allows replaying activity.
- Edit Icon (future development): Placeholder for future functionality to modify saved activities.
- Brain Icon (future devlopment): Will provide insights into the science behind the activity.

<div>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/app/home-screen.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/app/profile-screen.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/app/history-screen.jpg" width="300" height="600"/>

<img src="https://github.com/amosproj/amos2024ws04-personalized-play/blob/5962c355a4073e29ec2983b3b43575bc659d48d2/Deliverables/sprint-14/screenshots/app/favorites-screen.jpg" width="300" height="600"/>

</div>

# 🏆 FAQs

Coming soon!