### MainActivity 

Checks whether it is a new work day which requires a rebuild of the SQL database, starting DBHandler if necessary. Also checks if there is any data already within the database, starting NetworkHandler to retrieve data if necessary. Starts and stops the 5-min interval server updates whenever necessary. Organizes overall app flow. 

### NetworkHandler 

Handles data transfer between the web server and the device using a Volley implementation to send and retrieve data using a URL. 

### VolleySingleton 

Volley implementation using Singleton pattern as there can only be one class instance during the entire app lifecycle. Uses RequestQueue to queue Get and Post requests to the URL. 

### UpdateService 

Non-binding service that uses ScheduledExecutorService with one thread for sequential updates. Scheduled to update both the web server and the device every 5 minutes. 

### DBContract 

Non-instantiable contract class that dictates the structure of the SQLite database. It also includes create and delete SQL commands for each table. 

### DBHandler 

Handles the creation and deletion of the SQLite database and also organizes the data into a KeyHandler ArrayList with each KeyHandler containing the primary keys for all the columns for one trip. 

### LandingInputActivity 

Activity that is only used once a day. At the start of every work day, the user has to choose the starting driver and vehicle plate number for the first trip of the day. Subsequent changes can be made in the LandingActivity navigation drawer. 

### LandingActivity 

Activity for choosing which trip to embark on, filters trips per route. Uses a navigation drawer that is used to change driver and vehicle assigned for each trip. Uses UpcomingTripsFragment for displaying upcoming trips. 

### UpcomingTripsFragment 

Displays filtered upcoming trips using TripRecyclerAdapter to populate each data item in the dataset as well as assign each item with an onclick method that opens TripDetailsDialogFragment. 

### TripDetailsDialogFragment 

Displays the passengers of selected trip item using PassengerManifestRecyclerAdapter. 

### EmbarkationActivity 

Activity for embarking passengers for a chosen trip. Embarkation can be manual, through clicking the passenger item, or through ID barcode scan. Uses PassengerManifestFragment for displaying list of passengers. 

### PassengerManifestFragment 

Displays list of passengers using EmbarkationPassengerRecyclerAdapter to populate each data item in the dataset. 

### TripActivity 

Activity for when the device is enroute. Uses OnTripPassengersFragment to display the passengers still on the trip with disembarked passengers being removed from the list. Disembarkation can be manual, through clicking the passenger item, or through ID barcode scan. 

### OnTripPassengersFragment 

Displays currently embarked passengers using OnTripPassengerRecyclerAdapter to populate each data item in the dataset. 

### TripSummaryActivity 

Activity that shows the details of completed trip. Details are trip route, departure time, arrival time, driver name, vehicle plate number, and count of passengers. 

### GPSFence 

Custom GeoFence implementation for creating an area around each stop of the trip route where the passenger can be disembarked. 

### GPSHandler 

### Implements LocationListener. 

Handles the GPS functionalities of the app as well as checks if the device is within a GPSFence. 

### JSONHandler 

Handles the parsing of JSON data to the SQLite database and vice versa to be sent back to the web server. Note that the data sent back are only the tables that have been edited by the app i.e. Trip, Reservation, Passenger tables. 

### KeyHandler 

Holds the necessary primary keys for one trip and handles the retrieval of data from the SQLite database using said primary keys. 

### ScanActivity 

Activity that sets up and collects data scanned by CustomCaptureActivity. 

### CustomCaptureActivity 

Activity for ID barcode scanning, extends the basic CaptureActivity of the ZXing Barcode scanner external library. It is an empty class as it only extends CaptureActivity, where the changes to the class are included in the Android Manifest, the most important of which is the fixed portrait orientation. 

### Stop 

Holds the information for one stop on the route including stop name and stop coordinates.