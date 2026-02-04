## Company:
Edwin will be main contact - R&D, writes and maintains algorithms
William is product/business side of things
App designed in house, hardware (hub, thermostat, programmer) outsourced
Hub team, cloud team, R&D team (responsible for energy service)
Owned by BUUK

## Heat pumps:
Gas will be banned in new homes in next few years so will probably be replaced
with heat pumps or heat networks
Retrofit market is much bigger - gas boilers often being replaced with heat
pumps
Heat pump can’t produce hot water in such great volumes so heats up a hot
water tank - more like traditional boiler system than gas combi boiler
Heat pump cannot raise temperature very quickly, whereas traditional boiler will
turn on or off to maintain desired heat
When eco heat is on, heat pump will pre-heat to reach desired temp by the
chosen scheduled time - traditional boiler would turn on at desired time and
stay warm until end of scheduled period, heat pump will gradually heat up to
reach desired temperature at the specified time
Water works the same but user can specify how much hot water they want at
that time (low, medium, or high)

## Data, models, and hub:
Hub is off-the-shelf linux computer, but Passiv write own software to go on it
Energy service - set of learning and optimisation algorithms that run on the hub
(written in Python), could theoretically run algorithms on cloud
Learns characteristics of the home and updates according to last 7 days of data
Get flow and return temps, flow rates, outdoor temp, location of property,
weather forecast - use this to build up a thermal picture of the heat loss of the
home and hot water tank
Learning and optimisation algorithms on hub - learning info about house and
user preferences, and using that to operate the heat pump for lowest bill cost
possible
Aim is to be lowest cost not necessarily most efficient
Two models - one for water one for heating
Use customer requests, interactions, and internal house temps to infer user
behaviour
No explicit data e.g. customer has lowered their set point temp because they
are too hot
Temp read every 2mins
Can see temp set points, tariff rates, solar forecast, system states, and heating
status text that gets displayed on thermostat and app

## App:
Figma - used to design app screens
Can set up a schedule and temp
Can only turn smart eco heat on by downloading the app - acts like traditional
thermostat without this
User and installer help center on app
Heating status is what currently explains heating to user (shown on app and
hub)
3 state messages - blank, heating to x degrees until x time, eco heating to x
degrees by x time
Explanation of eco heating in app during app demo
Heating status icon on app - off, heating, eco
Interface basically identical on app and hub
Can only interact with thermostat or app to change temp
Up, down buttons on app to set/change temp
Can interact with heating and water independently

## Problem:
Need to reinforce to user what is going on and why
Also interested in installer perception - flow rates and temp etc available to
them on portal but is the running of the system explained well to installer
Focus on home owner experience
Identify where user may have taken a “corrective action”
Haven’t done customer feedback e.g. why did you turn the heater off?, only
have marketing user feedback
Some feedback shows people often think they know better - not really
designed for them, aim of the product is to make heat pumps easier for the
average person
“In the moment” context explanations for heating choice could be helpful e.g.
cheap tariffs, its sunny so solar is good, cold outside so house will likely lose
heat in a few hours, etc…
Consider cost and time to run calculations on the hub or the cloud -
calculations finishing 30 mins after data reading not very helpful to user


## Next steps:
William will send PDF or Google Drive of app and hub pages
Ask Edwin about data and model access next week
Regular meetings Mondays 2-3 pm
Download app to see how customers can interact