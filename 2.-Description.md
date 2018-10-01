## 2.1 Product Components

The project will consist of a client, server, and a database.

### 2.2.1 The Client

The client is the application that user will download which will be the direct line of communication from the user to the rest of the components, including other clients. 

Providing a visually appealing GUI is essential to the client seeing that user interaction will be the main means of communication with the network. In saying that, everything should be built around the GUI. For the GUI we will be using Android Studio as the IDE as well as Java as the primary programming language.

### 2.1.2 The Database

A database, in general terms, is an organized collection of data that is stored electronically. The purpose of the database in this particular application is to store user profiles. These profiles contain the user's pill allergies and current medications.

The database will be built using MongoDB. The data within MongoDB is stored in a JSON style document. The database will connect to a server in which the data is stored. Then from the server, be able to pull the data for the user to see.

