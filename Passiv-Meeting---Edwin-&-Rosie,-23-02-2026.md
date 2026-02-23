
## Introductions
Rosie Barker
- R&D Team with Edwin
- Writes hot water algorithm
- Building API tool

## Data
Thanks to Edwin
Clarifying the holes in the data - resolved by new data shared

Questions:
Regular spikes in the flow temperature: what is causing this?
- Some homes may be on "time of use" tariffs 
- Define "regular spikes"? These occur at regular intervals 
- Missing tariff data :(
- "Tariff rate" in data: - we have this empty, this may only be visible from late January/December
- Power field: missing in our data, confirmed by Edwin

User set point:
- "When they want to be warm"
- 8 degrees is fairly meaningless; don't want pipes to freeze. But room temp never reaches this, acts as a default.

If a house has two zones, is the zone with the highest set point prioritised or do you average?
- Keep both zones warm if we can
- There may be circumstances, extreme cases, where other things need doing.
- Run heating in both zones as required - may alter by cost etc
- Generally, service both zones; most of the time this is 50% to each.
- In long running scenarios: all can plan and optimise both zones; sudden changes won't be handled well.

How the data is captured - event data, constantly at 22 degrees at set points. 
- Supposedly, data should exactly match between two files
- Temperature file gives net current set point taking into account all the changes (no differentiation between set point and override)
- Events file stores all changes etc
    - Override = tapping up or down on the hub/temperature

One of the houses is missing ext temp data: 30097
- Edwin needs to raise this with the cloud team 
- Home might be in Northern Ireland + very early home to adopt tech so this could be missing.

## Packaging up the API
- Rosie hopes to have finished up packaging the model by end of week
- Needs to be reviewed by the cloud team by end of this week; may need some changes
- She will send some examples of things to be changed and how to set inputs etc
- Rosie happy to add anything in later that we may also want to control
    - email her for new things or with new questions :)
    - Should be able to configure: heating schedule; tariff; solar panels on/off etc
- Output data: json

