Welcome to Pre-Flight Flight Planner. This page will give you a first introduction how to plan a flight.

# Starting Pre-Flight

To start Pre-Flight, you need to download the latest binary from [https://github.com/rdnp/pre-flight/releases](https://github.com/rdnp/pre-flight/releases) or build Pre-Flight from its sources.

After this, navigate to [http://localhost:8080](http://localhost:8080)

You should see a page like this:

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/first-start.png)

# Creating a First Flight and a Trip

After having started Pre-Flight, you can start creating the flight for your first trip.

Let's start with a flight from Pattonville (EDTQ) to Schwäbisch Hall (EDTY), with Heubach (EDTH) as the alternate.

For this, simply click on the "Create Flight" button on Pre-Flight's landing plage. You should now see the empty flight editor.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-editor-empty.png)

Now start entering some details for the flight. Please enter origin, destination, alternate, first and last point of the route, and give the flight a name. You may also enter trip details like date, time and aircraft information.

The editor should now look similar to the screen shown below:

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-editor-flight-details.png)

After this, you could already save the flight (click "Save") and return to the flight list (click "Return"), where a link should be now showing up with the name of your created flight. Click the link there to re-open the editor. You're now back where you were after entering the flight details.

Well, there is one difference. You might have noticed that upon clicking "Save" your trip details disappeared from the view. This is described in the next section.

## Entering Trip Information

For every flight, Pre-Flight provides the option to enter several trips. This feature is useful if you want to fly the same route on several days. That's why when you click on "Save" with the "Create new Trip" option selected, your trip will be saved additionally to the flight and the information will disappear from the view.

Open the trip selector box to see the trip you have created.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-editor-trip-selection.png)

Note. A trip holds all information that could vary between two flights sharing the same route. This is the information under Trip details and the information in the Flight Route section is right of the point list. So everything starting with VAR, the magnetic variation belongs to a Trip. This is just to remind you that even the magnetic variation needs to be checked before flying a route planned some years back, as it changes, though in a very slow pace.

Now you are ready for starting with route planning, which is described on [its own page](https://github.com/rdnp/pre-flight/wiki/Route-Planning:-First-Steps).

## Related Overview Pages

1. [Pre-Flight Flight List](https://github.com/rdnp/pre-flight/wiki/Flight-List:-Overview) 
1. [Pre-Flight Flight Editor](https://github.com/rdnp/pre-flight/wiki/Flight-Editor:-Overview)
