This guide introduces you to the route planning process using the flight from the flight planning introduction. Please first read the [flight planning introduction](https://github.com/rdnp/pre-flight/wiki/Flight-Planning:-First-Steps), if you haven't done so, yet.

# First Route

First, create or open a flight for which you want to plan a route. You should see something like this:

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-editor-flight-details.png)

Now, start inserting points between the first and last point of the flight. You can do so by clicking the "+" symbol between two points. Just add as many points as you need to start with. 

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-editor-add-point.png)

If you have added too many points, the "-" symbol left of a point removes the unnecessary points.

_Note. In its current version, Pre-Flight does not prevent you from removing all points from a flight, in which case the flight becomes unusable. If you have removed all points from the route, you have to delete the now unusable flight from Pre-Flight's landing page and create a new flight to start over._

Start creating the route for your flight by entering the point names, true courses, distances and minimum safe altitudes. In our case, we will plan from EDTQ via LBU and DKB VORs to EDTY.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/first-route.png)

The courses and distances used in the example are shown below.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-route-to-dest.png)

_Note. The shown route example is just to illustrate the tool. It might not be sufficiently accurate to operate a flight. Please use up-to-date maps to get true course, distance, and minimum safe altitude for your flights._

After planning the route, we notice that there is no segment for the alternate. So we add it.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-route-to-dest-next.png)

Now, what happens is that first your entered data for the last segment vanishes. However, after entering "EDTY" as the first but one point, it will reappear.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-route-dkb-edty.png)

_Note. Point names must be unique across flights. Always first enter the point name and then enter the route segment details. The tool will look up in its database if the route segment between two points is used in any other flight and fill in the details for you if so. **If you change the true course or distance of a route segment, it will be globally updated in all flights.** So you cannot use points with the same name depicting different locations in different flights. Use prefixes, suffixes or define your own naming convention to make all your points globally unique._ 

After this, you are ready to enter the alternate route segment from EDTY to EDTH and your route is complete.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-route-to-altn.png)

# Trip Planning

Now, we can plan the trip for this route. Remember the trip selector?

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-editor-trip-selection.png)

Please select one trip you want to edit. Or simply select "Create New Trip".

First, we will enter the magnetic variation. In our case it's the same in all trip segments. To make this easy to enter once for all trip segments, simply tick all checkboxes at the end of the segments:

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-editor-edit-all.png)

Now enter the variation in any of the variation input boxes:

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/enter-variation.png)

_Note. You could save one click by checking only the last three segments and use the input boxes of the first segment. This would also update all segments. This is as the segment where the data is entered is always updated._

After this, let's edit only the cruise segments (all but the first trip segment). Uncheck the edit box on the first segment (as it's a climb segment) and use the input boxes of the other segments to enter details. In the example, we use a wind out of 350° with 10 knots, a planned altitude of 5000 feet, a true airspeed of 117 knots, and a fuel consumption rate of 12 GPH. 

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/enter-cruise-info.png)

Now, uncheck all check boxes to edit the climb segment separately. Assign it a different fuel consumption rate, true airspeed, wind, and altitude at your convenience.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/enter-climb-info.png)

At this point, I start realizing that my climb does not end at LBU VOR, it continues until some point between LBU and DKB. To cover this, we should introduce a time-limited leg. This can be achieved by editing the time of the affected leg, in this case the one between LBU and DKB. Simply enter 4 minutes, which is the remaining climb time after passing LBU.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/enter-time-limit.png)

This will immediately create a new leg for completing the climb after LBU:

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-route-with-climb.png)

_Notes:

1. Every keystroke in the time field of a trip segment will immediately create one time-limited leg for it. If you want to enter a time limit more than 9 minutes, enter the first digit, wait for the UI to show the leg and then change the time limit on the newly created leg.

1. To remove a time-limited leg, simply set its time to zero.

1. Time-limited trip segments can be used to cover climb, descent, training oprations and additions of time / fuel reserve for approaches and departures. These time-limited segments will not result in an update to the navigation points._

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/flight-route-with-climb.png)

Congratulations. You have just completed your first flight route.

![Screenshot](https://github.com/rdnp/pre-flight/blob/master/userdoc-images/first-flight-done.png)

Please do not forget saving the flight.

## Related Overview Pages

1. [Pre-Flight Flight Editor](https://github.com/rdnp/pre-flight/wiki/Flight-Editor:-Overview)
1. [Pre-Flight Flight Editor: Route Planning](https://github.com/rdnp/pre-flight/wiki/Route-Planning:-Overview)