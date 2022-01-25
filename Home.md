Welcome to the pipettiertier wiki!

Here we collect **Tips & Tricks** and **How to's** to get the most out of our [Opentrons OT-2](https://opentrons.com/)

# How to???

### How to modify a workflow from Jupyter Notebook


# Tips & Tricks

* Make sure there is a delay between `touch_tip` and moving to the next well of an 384-well plate. If not, the `touch_tip` will lead to a strong vibration of the tip that has not settled when plunging into the next well. That will in turn most likely cause a collision with one of the wells' walls. Alternatively, you can reduce the speed of `touch_tip` with the `speed` parameter.

## Python Scripts & Workflows

# Troubleshooting

Pipette is not aspirating/dispensing equal amounts?

&rarr; Check the pipette's z-calibration! The pipette might touch the bottom of the well while aspirating or dispensing, thus, just building up pressure instead of allowing a flow.




