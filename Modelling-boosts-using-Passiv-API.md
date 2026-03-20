## Research question:
When a user increases goal temperature for current time when heating is already on (during a set point), how much extra energy/power/cost is expended trying to meet the new target?


## Problems:
- No way to simulate overrides within the model, where the scheduled set-point returns to an "original" schedule.
    - Have to simulate boost/override as an increase in the scheduled temperature at the current time and have current time within a set point
    - Problem is, that then is the set point temperature for the next day
    - and because the model runs for 36 hours, this future set point temperature influences the model's behaviour now MORE than the increased set point at the current time (which the model will struggle to meet if its too high, and the disparity between current temperature and boost temp is too great; hence, its likely to ignore this)

## Potential resolutions:
- Ability to alter the simulation length - if this could be set at 24 hours instead, this would resolve the issue
- One of:
    - Ability to set set points that cover the whole 36 hour period (differ between day 1 and day 2)
    - Ability to set override/boost temperature and duration which is separate to the schedule
- Ability to pretend an override/boost will happen, and have model predict as if it doesn't know that (so can start simulation earlier and see the change in behaviour clearer) 
    - This fundamentally changes how the model works, so probably not that one
- Run a three stage simulation process see [here](https://github.com/PracticeOrientedAICDT/PassivUK_Project_Spring_2026/wiki/Modelling-boosts-using-Passiv-API#three-stage-simulation-plan)

## Might also need:
- Set start flow power in/out, temperature etc (or at least understand if this is consistently initialised)


## Three stage simulation plan
Run 5 API calls in total, all starting from the same inital fixed conditions at midnight.
Stage 1 is shared — midnight to 07:15, base schedule only. Both scenarios are identical here so we only run it once. At the end we read off the room and tank temps to use as starting conditions for Stage 2.
 
Stage 2 is where they split. Baseline just continues the base schedule from 07:15 with no override. Override sends the boosted setpoint (25°C) landing immediately at 07:15 (by changing the start_datetime), dropping back to the base schedule at 10:00. Both run from 07:15 to 10:00 and we sum the energy in that window only.
 
Stage 3 is shared in structure but run separately for each scenario, because the room temps coming out of Stage 2 are different. Both send the full base schedule from 10:00 to midnight.
 
Total cost = Stage 1 (same for both) + Stage 2 (the override window) + Stage 3 (aftermath).
