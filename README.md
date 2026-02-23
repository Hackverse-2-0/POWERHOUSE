# 🏆 HackVerse - Team Repository

Welcome to your official team repository! This is your workspace for the duration of the hackathon. Please read the rules and evaluation guidelines carefully before you begin coding.

## Hackathon Rules & Evaluation Process

To ensure fairness and track your progress, this hackathon features a strict two-phase evaluation process. **You must push your code to this repository to be evaluated.** Code residing only on your local machines will not be graded.

### Evaluation 1: The Midpoint Check
* **Deadline:** 12:15 PM
* **Requirement:** You must have your initial project structure and foundational code pushed to the `main` branch. 
* **Purpose:** This check ensures your team is on track, actively collaborating, and has a viable concept in motion. Mentors/Judges will review your commit history and current progress.

### Evaluation 2: The Final Submission
* **Deadline:** 5:00 PM
* **Requirement:** Your completed project must be fully pushed to the `main` branch. 
* **Purpose:** This is the final version of your project that will be judged for the hackathon prizes.

### STRICT CODE FREEZE POLICY
**No modifications will be accepted after the Development Time ends at 5:00 PM.** Exactly at the deadline, all team repositories will be **Archived** and converted to **Read-Only**. 
* Any unpushed local commits will be lost and cannot be submitted.
* Late submissions, pull requests, or requests to add "just one last fix" will not be accepted under any circumstances.
* **Tip:** Push your code frequently! Do not wait until the last 5 minutes to push your entire project.

---

## Project Details (Team to fill this out)

*Please overwrite the information below with your actual project details before the final evaluation.*

### Team Name: 
Powerhouse

### Project Name:
Scoutly

### Project Description:
Scoutly is a gamified tourism and exploration platform that encourages people to discover and document hidden places in their city or around the world. Users can upload a photo of a location, automatically capture its GPS coordinates, and claim themselves as the discoverer. Each discovery is pinned on a live interactive map, creating a community-driven exploration network that promotes outdoor activity, local tourism, and physical movement.

The platform solves the problem of tourism being concentrated only in popular, overcrowded locations while many unique local spots remain unnoticed. By adding recognition and a discovery-claim system, it motivates users to explore beyond mainstream destinations. The application is built using Next.js for the frontend, Firebase Authentication for user login, Firestore for storing discoveries, Firebase Storage for images, and Google Maps or Leaflet for the interactive map interface.

### Setup & Installation Instructions:
1. Clone the repository:

git clone [https://github.com/yourusername/your-repo-name.git](https://github.com/yourusername/your-repo-name.git)
cd your-repo-name

2. Install dependencies:

npm install

3. Create a .env.local file in the root directory and add the following Firebase environment variables:

NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id

4. Start the development server:

npm run dev

5. Open the application in a browser:

[http://localhost:3000](http://localhost:3000)

Make sure Firebase Authentication (Google Sign-In), Firestore, and Storage are enabled in the Firebase Console before running the project.
