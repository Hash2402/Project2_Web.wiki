# Snap Voyage

## Web Link https://snapvoyage-443602.uc.r.appspot.com/
## Group number-4


### Sreeraj Anoopraj Sreekala 

### Harsh Sharma  

### Mihir Daka  

### Introduction and App Purpose

The Photo-Based Travel Journal web app is designed to help users effortlessly document and relive their travel experiences by organizing and summarizing their photos. By leveraging the Google Vision API, the app analyses images from a user’s Facebook albums to detect landmarks, locations, activities, and objects. It automatically arranges the photos into a chronological timeline, generating personalized travel stories with detailed captions and maps of where the photos were taken. Users can customize their travel journal, add descriptions, and visualize it all as an interactive webpage, making it an ideal tool for travellers who want to showcase their adventures without the hassle of manual organization.

## Code Description

### Backend  : https://github.com/mihirdaka/snapvoyage-backend

### Frontend : https://github.com/mihirdaka/snapvoyage-frontend

## Demo App Working
 
 The user will login into the app using his credentials and, using the pinterest api, will fetch the photos from pinterest and the google vision api will detect the labels from the images and groupthem based on similar labels.Then,it will use the open AI api to create a description of each group and then create a collage showing all these collaged images and their descriptions.

## GAE issues and Datastore
### Datastore
1. const pinRef = db.collection('pins').doc(pin.id);<br>
This creates a reference to a Firestore document within the pins collection. The document is identified by the pin.id, which is the unique ID for each pin. This is a "read" reference to the document that can later be used to read, write, or delete the document.

2. await pinRef.set(pin);<br>
This query writes data to the document referenced by pinRef. If the document already exists, it will be overwritten with the new data. The pin object, which contains details like created_at, description, image, id, and title, is saved to the Firestore document.

## Java code classes 

## End Results





