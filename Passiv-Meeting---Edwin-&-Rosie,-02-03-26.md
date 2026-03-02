Questions and discussion followed two themes: data contents and the Passiv model.

# Data:
## Water temp vs flow temp:
* Diverter valve variable - should be binary value indicating whether hot water or space heating being used
    * We don't have this value; we have space heating binary or hot water binary
    * If both of these are off - flow temperature shouldn't be used
* Better to focus on room temp and user setpoints
* Biggest spikes are often correlated with the hot water heating
    * This is expected and well-understood by Passiv

## More data?
* Patterns with user interactions; when they do things etc
* Priya thinks - more data would be beneficial, this would happen next Monday
* Plan for Monday:
    * Power data
    * User interaction data + existing data
    * 100 homes potentially
 
## Tariff data:
* Why does this start half way down dataset?
    * This was only added in February
    * Data from earlier could be gathered if needed
    * Tariff can be assumed to follow the same pattern in the past

## ECO Heat on vs off
* 1/3rd ish will have eco heat off
* Could we have a binary ECO Heat on/off value in the timeseries data?
    * Yes, should be easy for them
    * We could also do this ourselves - every time something is changed it should be in the user interaction file
    * Only exception: if the hub has been disconnected from the wifi for extended period; could miss event like that

# The Passiv model
## Power and making a temperature predicting/power predicting model
* They don't really see the point in us doing this, reinventing the wheel
* They tell it the physics and house warming properties etc
* We don't have power data in our datasets
    * They could add a variable like this
    * But each heat pump is very different so may need to filter to a side set
* Colleague away, would take till Monday
* Could have more homes as well

## Model API update:
* IT haven't been super helpful in doing the access
* But as of today have the access keys needed!
* Just needs testing and approval for deployment
* Hoping! Early this week! Hopefully Wednesday
 
## Two halves to model:
* Characterising data to predict how home responds to power
* Controlling heat pump and what you want the power profile to be
* May need to give us learned parameters for each home; so can run the model for a specific home in our list
 
