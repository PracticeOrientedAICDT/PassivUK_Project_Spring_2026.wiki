This is a potential way that the Passiv model could work, conjectured from Edwin's email and David's musings.

Two part model:
1. Use ML to forecast the house temperature over time
2. Use controlled-variable gradient descent to choose the controls (flow temperature, power) needed to meet the constraints (predicted temperature) at each time step
    * Model should be penalised here if temperature doesn't match the set point temperature set by the user


## 1 - Forecasting



## 2 - Model predictive control
[Model Predictive Control (MPC)](https://en.wikipedia.org/wiki/Model_predictive_control) controls a process while satisfying a set of constraints
* i.e. control the operation of a heat pump while constrained to meet user set points and minimise cost/energy etc
* "The main advantage of MPC is the fact that it allows the current timeslot to be optimized, while keeping future timeslots in account."

