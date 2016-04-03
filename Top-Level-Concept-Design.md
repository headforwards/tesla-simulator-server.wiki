So that we're all on the same page as to how it'll all fit together:
(app refers to the controller client and sim refers to the car view client)

* The app can start and create a car (it cannot share a car with another app as could get confusing for users/testers)
* App->car is a 1-1 relationship
* The server maintains a list of cars created by the connected apps
* If the app is disconnected, the client remains alive, but notifies the sim that there is a connection problem
* The sim displays a list of current cars (created by apps) and enables selection and view of a car
* Sim->car is a many-1 relationshipt
* The sim may have multiple instances/users looking at the same car

![](https://drive.google.com/open?id=0B7KGuEakMUgXZl9jeDJOOUJmZ2s)