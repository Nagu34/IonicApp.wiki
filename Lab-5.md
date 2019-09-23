#              Advance Software Engineering, Course 5551 Lab Assignment 5
                                      
> ### NagaBabu Chilkuri(class id = 4) 

> ### Bharani Yellanki(class id = 27)

## Introduction :

### Objectives:

1. Create your own firebase account enable authentication using email and password 

1. Use at least one Cordova plugin. 

1. Save the results obtained from the step -2 into any of the cloud services like firebase Real-Time Database/storage to the user’s respective account such that when he login again it should display the previously stored data.

1. Deploy the application to Web/Android/Ionic

## Implementation.

### Step-1 :

1. Create a new project with ionic using:- ionic start myApp blank
1. Create three pages like Register, Login and Home pages.

### Step-2:

Create a Firebase account with the project name.

![](https://user-images.githubusercontent.com/15259752/65417206-202fb400-ddbf-11e9-91c4-eb9d04c43c35.png)

### Step-3:

Create a Web-app project in the firebase account and get the required credentials.

![](https://user-images.githubusercontent.com/15259752/65417342-743a9880-ddbf-11e9-84ea-b1568b3e1368.png)

### Step-4:

Add Firebase credentials to the ionic application and perform register and login authentication.


![image](https://user-images.githubusercontent.com/15259752/65417776-7c470800-ddc0-11e9-9026-92ff8f8b4458.png)  

### Step-5:

For Firebase authentication add AngularFireAuth module library to the app and create required fields for authentication like Email and password and call the CreateUserWithEmailAndPassword methods to save data to the firebase.


![image](https://user-images.githubusercontent.com/15259752/65418095-47878080-ddc1-11e9-8eb7-74b5f9c88927.png)


![image](https://user-images.githubusercontent.com/15259752/65418175-7bfb3c80-ddc1-11e9-9a2c-95a1c2a05938.png)


### Step-6:

**Here, We have used Cordova Geolocation plugin**
Upon clicking on the Get Position button, a popup comes up which asks for permission to use the current location. Based on that location, the plugin returns the coordinates of the current location which is displayed on the screen.

![image](https://user-images.githubusercontent.com/15259752/65418383-f035e000-ddc1-11e9-8182-ddc52c6a9402.png)

![image](https://user-images.githubusercontent.com/15259752/65418496-2ffcc780-ddc2-11e9-9624-661fca5c2a7b.png)

### Step-7:

In this app to store the obtained real-time locations, here we are using the RealTime Firebase database. To store the data, we are using AngularFireDatabase library to be imported.

Here, we are using push method to store data into to firebase.
> this.db.list('items').push({ content: this.latitude + ',' + this.longitude + ',' + this.accuracy});

![image](https://user-images.githubusercontent.com/15259752/65418383-f035e000-ddc1-11e9-8182-ddc52c6a9402.png)

![image](https://user-images.githubusercontent.com/15259752/65419353-15c3e900-ddc4-11e9-80e1-43c1310b65e6.png)

![image](https://user-images.githubusercontent.com/15259752/65419548-7eab6100-ddc4-11e9-81c4-2d8c308ad5de.png)

# Ionic/Android deployments:

![image](https://user-images.githubusercontent.com/15259752/65419682-d21daf00-ddc4-11e9-8047-f68bbecfa85f.png)

![image](https://user-images.githubusercontent.com/15259752/65419761-fd080300-ddc4-11e9-8e73-553b7324b802.png)

![image](https://user-images.githubusercontent.com/15259752/65419787-0d1fe280-ddc5-11e9-9314-603bb4fa2785.png)

![image](https://user-images.githubusercontent.com/15259752/65420011-abac4380-ddc5-11e9-9441-2a3a229f8b1e.png)

# Contributions:

## Nagababu Chilukuri:

Implemented firebase authentication with login and registration.

Implemented ionic Cordova plugin.

Contributed by reporting to canvas,github and assignment report.

## Bharani Yellanki.

Implemented Firebase Storage and credentials authentication.

Created and implemented an Emulator connection with android.

Contributed by reporting to canvas, Github and assignment report.

# Conclusion.

Here, We successfully implemented the Ionic firebase and Emulator connection and got hands-on experience to publish the application.

