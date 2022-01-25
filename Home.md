Welcome to the pipettiertier wiki!

Here we collect **Tips & Tricks** and **How to's** to get the most out of our [Opentrons OT-2](https://opentrons.com/)

# How to???

### How to run one of our Jupyter Notebooks?

Open the Opentrons App on your PC and make sure the robot is connected. You can then launch the Jupyter Notebook on the robot's server. When your browser window opens, you will see our protocols. After opening them you can run the code cell-wise with `shift + enter`.

### How to calibrate labware that is used in the Jupyter Notebook?

You will unfortunately have to create a dummy protocol with the labware you use using the [opentrons protocol designer](https://designer.opentrons.com/). For our own protocols, you will find such a dummy protocol here (TO-DO).

### How to modify a workflow from Jupyter Notebook

# Tips & Tricks

* Make sure there is a delay between `touch_tip` and moving to the next well of an 384-well plate. If not, the `touch_tip` will lead to a strong vibration of the tip that has not settled when plunging into the next well. That will in turn most likely cause a collision with one of the wells' walls. Alternatively, you can reduce the speed of `touch_tip` with the `speed` parameter.

## Python Scripts & Workflows

# Troubleshooting

Pipette is not aspirating/dispensing equal amounts?

&rarr; Check the pipette's z-calibration! The pipette might touch the bottom of the well while aspirating or dispensing, thus, just building up pressure instead of allowing a flow.




