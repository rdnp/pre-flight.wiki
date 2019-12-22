The route planning within the [Flight Editor](https://github.com/rdnp/pre-flight/wiki/Flight-Editor:-Overview) consists of three main sections from left to right:

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/overview-route-editor.png)

## Route Information

The red box contains the flight route, which is valid for all trips of this flight. Here you can make changes by inserting / removing points, changing magnetic course and minimum safe altitude. 

For entering a point, always first enter the point name, then its values. This is important, as the point with the given name has been created in another flight previously, its information will be reused. So if there is already a route segment between two points in the DB, you do not have to recreate it for a new flight.

For adding or removing points, use the "+" and "-" buttons.

_Notes on points in Pre-Flight: 
1. In its current version, Pre-Flight does not prevent you from removing all points from a flight, in which case the flight becomes unusable. If you have removed all points from the route, you have to delete the now unusable flight from Pre-Flight's landing page and create a new flight to start over.
1. Point names must be unique across flights. Always first enter the point name and then enter the route segment details. The tool will look up in its database if the route segment between two points is used in any other flight and fill in the details for you if so. If you change the true course or distance of a route segment, it will be globally updated in all flights. So you cannot use points with the same name depicting different locations in different flights. Use prefixes, suffixes or define your own naming convention to make all your points globally unique._

## Trip-Specific Route Segment Input

In the blue box, the user can enter all information needed for planning the trip. This information will change with the selected trip and will disappear once the user saves the flight until respective the trip is selected again. You can modify the magnetic variation, fuel consumption rate per hour (e.g. in gallons or litres), wind direction and speed, true airspeed, and the altitude in feet at which you intend to fly the respective segment.

## Trip-Specific Route Segment Output

The orange box shows the information Pre-Flight computes out of your inputs. It comprises the magnetic course, magnetic heading, ground speed in knots, time in minutes and used fuel of the segment. The used fuel will be in the unit you entered in the fuel consumption rate field.

## Other Controls for Editing

In the green box you see checkboxes. If you check any of those, entering data in any field of a specific kind will also update the row where the checkbox is in. This way you can edit the same type of information in several rows at once. For instance, if you check it for row 2 and then enter a variation value in VAR field of row 1, this will also be updated in row 2. 

_Note. The edit checkbox will update information you enter while it is checked, while unchanged information remains as is. So it cannot be used to copy or sync previously entered values from one row to another._

The time field within the orange box is the only field that you can edit. By entering it with the cursor and pressing any key from 1 to 9 on any route segment you will create a new time-limited leg for the route segment. This will show up on top of its associated main leg. There is an example for such a timed leg on the screenshot. On the time-limited leg you can simply edit the time limit to change the leg duration. Setting it to zero makes the time-limited leg disappear. Time-limited legs can be used to plan climb, descent, approach, departure and training segments of a flight that do not result in a change of route but are flown at different airspeeds or with different fuel consumption rates.

_Note. A timed leg is always flown in the same direction as the main leg. So the distance crossed during the timed leg will be deducted from the distance between the points of the route segment before computing the time of the main leg. If you want to cover no distance in the timed leg, you can set wind speed and true airspeed to a very low value (e.g. 0.1) as a workaround._