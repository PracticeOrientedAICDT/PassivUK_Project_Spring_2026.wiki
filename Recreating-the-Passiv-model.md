This is a potential way that the Passiv model could work, conjectured from Edwin's email and David's musings.

Two part model:
1. Use ML to forecast the house temperature over time
2. Use controlled-variable gradient descent to choose the controls (flow temperature, power) needed to meet the constraints (predicted temperature) at each time step
    * Model should be penalised here if temperature doesn't match the set point temperature set by the user


## 1 - Forecasting
Forecast 30 hour future window of house temperature from the current timestep, using:
* Desired heating setpoint at times in the future
* Time of use tariff (if any) at times in the future
* Demand response restrictions at times in the future (probably out of scope here, but shown on second slide)
* Weather forecast for times in the future
* Current "temperature state" of the house, e.g. current room temp, radiator temp, wall temp
* Learned house model (time constants for heat transfer between temperature vector elements)

Passiv model explicitly outputs:
* Predicted temperature as a function of time (room temperature, radiator temperature)
* Predicted heat pump power consumption and heat production as a function of time

## 2 - Model predictive control
[Model Predictive Control (MPC)](https://en.wikipedia.org/wiki/Model_predictive_control) controls a process while satisfying a set of constraints
* i.e. control the operation of a heat pump while constrained to meet user set points and minimise cost/energy etc
* "The main advantage of MPC is the fact that it allows the current timeslot to be optimized, while keeping future timeslots in account."

