# Exergame - Critterons Capture
## Mobile Application

### Game Description

The game consists of capturing and improving critterons, small creatures that you host in your hotel.
To get new critterons, train them, and expand your facilities, you must move around while battling other critterons and visiting points of interest.
Critterons are unique creatures and the main attraction of the game, each with its own traits. They have health, attack and defense stats, as well as special attacks that are influenced by their level.

### Development

The game is developed with the Unity engine. In addition, an API has been developed to manage the database. The API uses Spring Boot and the database uses MongoDB.


## API and Game Deployment

#### MongoDB Database

The database used in the project is **MongoDB**. Therefore, if you want to use the existing API with minimal changes, its use is recommended. With MongoDB you can have data both in a **local** or **online** environment. Below is a guide with the steps to configure this database. The guide is for having data locally, but the differences for having data online will be noted.

For convenience, installing **MongoDB Compass** is recommended, as it lets you view your connections in a simple way.

First you need to create a new connection and configure it:
If you are in MongoDB Compass, click the button that allows you to create a new connection:

![alt text](image-1.png)

After that, the following screen will appear:

![alt text](image-2.png)

In the URI you must enter either localhost with the port indicated if you want data locally, or the URI provided by MongoDB if you want an online database. In the second case you must create it from the MongoDB website. When creating the cluster from the website you are given the option to link it with MongoDB Compass, which provides the information to enter in the URI.

Once configured, click "Save & Connect".

After that, you can create within that connection a database named "Game". It will contain the following collections:

      - Critteron
      - GameInfo
      - Room
      - User
      - UserInfo
      - Mark

If you do not create them manually, they will be created automatically when you insert data.

#### Client – API Connection

Connections between the game and the server are handled by an **API**. The **route** to access this API is **configurable**; for that you only need to open the file `server_config.json` inside the `./Assets/Resources` folder of the Unity project.

**Parameters to configure in `server_config.json`**:

- **`baseURL`**:  
  Can be either `"http://localhost"` or an internet URL. It defines the base address of the server.

- **`port`** *(optional)*:  
  Optional. Use it when the address uses a custom port in the URL.

- **`apiVersion`**:  
  Defines the API version in use, so you can switch easily between different versions.

#### API – Database Connection

The database the API connects to can be defined dynamically. There are two options; all files mentioned here are in `DataBase\apiDinamica`.

**Manual configuration**:

1. Open a console as administrator; we recommend being in the directory `DataBase\apiDinamica`.
2. Create environment variables.
     - For an online database: set _MONGODB_URI_ to the database URL.
     - For a local database: set _MONGO_HOST_ and _MONGO_PORT_ to the corresponding host and port.
3. Run (nombre-jar-línea).jar or (nombre-jar-local).jar depending on whether you configured for online or local.

To build a .jar use **Maven** with the following command in PowerShell: `mvn clean package`.

To run the .jar use: `java -jar nombre.jar`

**Guided configuration**:

1. Run `launcher.bat` from a console as administrator in `DataBase\apiDinamica`.
2. Choose the option for remote or local.
3. Enter the values for each variable as prompted; this will create the environment variables.
4. `launcher.bat` will automatically start the .jar for the option you selected.

#### With these two steps you can easily configure the data flow.

#### Static Game Data

Some data must exist at the start for the game to be playable (critterons, rooms, and marks). To make uploading this data easier, there is the "DataUploader" project. In it you need to run the .jar depending on what you want to achieve. You must pass two parameters:

  - The first takes the values critteron/rooms/marks. This uploads data of the selected type.
  - The second parameter is the start of the HTTP request URL, i.e. where the API is hosted.

An example:

 java -jar target/dataupload-1.0-SNAPSHOT.jar rooms http://localhost:8080


## Main API Endpoints

Among the main endpoints available in the API are those in the allowlist:

**Authentication and Registration**:
  - POST /api/v1/newUser: Registers new users
  - GET /api/v1/login: Authenticates users and returns a JWT token
  - GET /api/v1/token: Generates an authentication token

**Game Information**:
  - GET /api/v1/gameinfo: Gets general game information
  - GET /api/v1/userinfo: Gets general user information

**User Management**:
  - GET /api/v1/user: Lists all users
  - GET /api/v1/user/{id}: Gets information for a specific user
  - GET /api/v1/userTop: Returns the top 3 users
  - GET /api/v1/userTopFriends/{id}: Gets the top 3 friends of a user

**Friends System**:
  - PATCH /api/v1/userPending/{id}: Manages pending friend requests
  - PATCH /api/v1/userSent/{id}: Manages sent friend requests
  - DELETE /api/v1/user/removeFriend/{id}: Removes a friend
  - DELETE /api/v1/user/removeFriendPending/{id}: Removes a pending request
  - DELETE /api/v1/user/removeFriendSent/{id}: Removes a sent request

**Critteron Management**:
  - POST /api/v1/critteron: Creates a new critteron
  - GET /api/v1/critteron: Lists all critterons
  - GET /api/v1/critteron/{id}: Gets information for a specific critteron
  - PUT /api/v1/critteron: Updates a critteron
  - DELETE /api/v1/critteron/{id}: Deletes a critteron

**Room Management**:
  - POST /api/v1/room: Creates a new room
  - GET /api/v1/room: Lists all rooms
  - GET /api/v1/room/{id}: Gets information for a specific room
  - PUT /api/v1/room: Updates a room
  - DELETE /api/v1/room/{id}: Deletes a room

**Mark Management**:
  - POST /api/v1/mark: Creates a new mark
  - GET /api/v1/mark: Lists all marks
  - GET /api/v1/mark/{id}: Gets information for a specific mark
  - PUT /api/v1/mark: Updates a mark
  - DELETE /api/v1/mark/{id}: Deletes a mark

**Rewards and Progress**:
  - POST /api/v1/gameinfo/weekRewards: Updates weekly rewards
  - POST /api/v1/gameinfo/weekRewards/{day}: Updates rewards for a specific day
  - PATCH /api/v1/user/{id}: Updates specific fields of a user

Each of these endpoints is designed to handle specific game operations, following RESTful principles. Endpoints not in the allowlist require authentication with a valid JWT token in the request header.
