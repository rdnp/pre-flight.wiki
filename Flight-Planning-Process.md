As a first step towards the architecture of the flight planning tool suite, I created a data flow diagram (DFD) to visualize the flight planning process - independent of the tools:

![Data Flow Diagram](https://rdnpohl.files.wordpress.com/2019/12/flight-planning-process-1.png)

Without the envisioned tool suite, all processes shown in the diagram are conducted manually by the pilot. The pilot uses tools for some of the processes (e.g. sometimes I create the weight and balance check or flight log in Excel or with a dedicated flight planning tool). Let's have a look at some more details of the single processes.

Process 1. This process decides on the date, the start and end point of the flight, the passengers and load, and the aircraft.

Process 2. This process derives the flight route, taking into account the preferences, the aircraft performance and the current weather situation. The output of this is a list of legs to be flown with the magnetic heading, time, distance, ground speed, and fuel consumption for each leg.

Process 3. This process checks the weather situation and notes down the temperature, pressure, and wind in the areas and altitudes passed. Moreover, the process must consider any weather warnings, and icing conditions to take into account during the flight.

Process 4. This process checks the load situation of the airplane taking into account the passengers, load, and fuel needed. It produces a report with the take-off, landing, and zero-fuel mass and checks the respective center of gravity.

Process 5. This process files the flight plan with AIS, which is then transferred to ATC. The flight plan contains the aircraft equipment, endurance, the flight routing, and some contact details of the pilot.

Process 6. This process finds the approach plates for the start airport and the destination airport. The approach plates need to be produced on paper it has not previously printed the same plates for one of the previous flights.

Process 8. This process fetches the relevant performance data from the aircraft manual, including climb performance, cruise performance, take-off, and landing performance.