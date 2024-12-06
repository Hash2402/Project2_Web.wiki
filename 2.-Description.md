
## Github Commits and Isssues

### Commits for both frontend and backend repositories
![WhatsApp Image 2024-12-03 at 9 28 12 AM](https://github.com/user-attachments/assets/c7371652-bdf8-4d15-93fc-4f028ba52e47)
![WhatsApp Image 2024-12-03 at 9 28 36 AM](https://github.com/user-attachments/assets/feb92744-7808-4006-8c94-6de0918ef3c4)

### Issues for both frontend and backend repositories
![WhatsApp Image 2024-12-03 at 9 28 48 AM](https://github.com/user-attachments/assets/8bbba8d9-b320-4b77-a3b4-9663ec6962c4)
![WhatsApp Image 2024-12-03 at 9 29 04 AM](https://github.com/user-attachments/assets/ac369645-7599-426c-aa33-43409c278ce7)

## List of Major files

### Major Files (Frontend) : 
* App.js : This is the starting point of the code.
* Login.js : This file holds the static content of the login page.This page further re directs to PinterestLoginButton.js
* PinterestLoginButton.js: This file calls the backend code for authorizing the user with pinterest login.
* Dashboard.js : Once authorized the user is prompted to this page which holds the users dashboard where the generated timeline will be shown.
* Timeline.js : This file includes the logic for fetching pins and other grouped data from backend and show them on the forntend.
* Collage.js : This file includes the logic for making photo collages and styling the timeline cards.
*.env : This file holds app credentials.

### Major Files (Backend) :
* app.js : This file starts the backend code.
* firebaseConfig.js : This file holds the firebase credentials for the project.
* photoController.js : This file fetches data from pinterest and then passes this data first to visionController.js and then to openAiController.js.
* VisionController.js : This file passes the pin to Google Vision API and gets the required outputs 
* openaiController.js : This file uses openAI to generate required prompts for the project.
* pinterestRoutes.js: This file routes the app to use the pinterestController.js file which in the end sends the data back to forntend.
* .env : This file holds app credentials.