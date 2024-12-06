In the web app we are using Google Firestore to store the data regarding the pins from pinterest.

## Firestore includes the following fields
* created_at: The time ate which the pin and the story was created
* description: This is the description provided by the user.
* id: This is nothing but the pin_id
* image: The url of the pinterest image
* title: The title of the pin provided by the pinterest account owner.

----
## Firebase 
#### Setup 
In order to use Firebase with node application the first things that needs to be done is install the firebace module using command<br>npm install firebase-admin<br><br>
For the backend the firebase credentials are saved in the .env file and can be used in the following way <br>
![Screenshot 2024-12-02 232552](https://github.com/user-attachments/assets/89ce6eb0-487c-4dd0-ac62-52093831f2e4)


----
#### Queries
1. const pinRef = db.collection('pins').doc(pin.id);<br>
This creates a reference to a Firestore document within the pins collection. The document is identified by the pin.id, which is the unique ID for each pin. This is a "read" reference to the document that can later be used to read, write, or delete the document.

2. await pinRef.set(pin);<br>
This query writes data to the document referenced by pinRef. If the document already exists, it will be overwritten with the new data. The pin object, which contains details like created_at, description, image, id, and title, is saved to the Firestore document.



----
### Datastore screenshots<br>
 ![Screenshot 2024-12-06 123839](https://github.com/user-attachments/assets/c28eda98-daba-43b9-b409-729b5ef9bc62)<br>
![Screenshot 2024-12-04 172026](https://github.com/user-attachments/assets/a679cd7a-7584-4f9f-b6a2-0410748e885b)
