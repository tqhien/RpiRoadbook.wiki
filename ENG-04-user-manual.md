# RpiRoadbook User Manual

## Adding a Roadbook

To add a roadbook, first connect via wifi on the RpiRoadbook and go to the main page : [http://192.168.200.1](http://192.168.200.1)

![Accueil](images/EN-index.jpg)

Under the list, click on "Add a roadbook" button.

On the next page, click on "Choose a file" ans select the one you want to upload. Then "Preview" to adjust the conversion parameters

You will get this page :

![Preview](images/EN-preview.jpg)

On the right, there's the 1st page preview. On the left, paramters to cut into waypoints : how many columns, how many lines per column, upper and bottom margins, read direction (from bottom to top or the other way)

On the bottom of the page, a preview of the first extracted line let you adjust the previous parameters.

Start the conversion with the OK button. A new page shows.

![Conversion](images/EN-conversions.jpg)

You need to wait for the list of all waypoints converted bedfore retruning to the homepage.


## Notes

From the main page, select a roadbook to go to note mode.

Choose the waypoint to edit with the top navigation bar.

![Notes](images/EN-notes.jpg)

Just above the waypoint line, you will find tools : from left to right select, drawing line, rectangular and text. Underneath, you'll find colour and per tools options : linewidth, transparency, font size and background colour.

After inserting a note, the select tool is toggled. So you need to select again a tool before adding another note.
You can select a note, move it around, adjust its properties.

For text, double click inside its box to edit the message. The box is adjustable to use wrap around style.

To start over a note, click on "Clear note". It is not possible to remove part of note.


## Removing a Roadbook

From homepage, toggle the roadbooks you want to remove and click "Remove selected". Both roadbooks and notes are deleted.


## RpiRoadbook start

By default, the RpiRoadbook starts on the last mode used : Rally, Zoom ou Road.

## Rally Mode
  - Roadbook selection
After splashscreen, a selection menu shows up :

![Select menu](images/EN-RB-00.jpg)

You have 5 seconde to cancel autostart with either up/down buttons. Choose the roadbook to load with a 0,5s long press on OK (not short press but juste a little longer). If no button was pressed, the autostart loads the las used roadbook. It is coloured red in the list. You will get to the last waypoint shown.

![Rally](images/EN-RB-01.jpg)

  - Roadbook waypoint change

Up and down buttons let you change waypoints shown. The default behaviour is going "down" to roll down the paper. You can change that in Settings. A short press moves by one waypoint, A long press goes directly to the beginnning or the end of the roadbook.

  - Widget navigation
In the Settings, you chose which pieces of information you wanted. To go from one to another to reset values, press on ok for approximately 0,5s. The selected widget appears inverted.

![Selected Widget](images/EN-RB-select.jpg)

Buttons have different actions depending the widget selected. See below.

  - Screen switch

To switch screen, select the status bar (the one with CPU temperature, time and CPU load) and do a long press.

On next start, the last screen will be used.

![Change screen](images/EN-RB-screen-change.jpg)

Example of a nightlight screen.

![Night screen](images/EN-RB-night.jpg)

  - Widgets
You will find below actions for each button accordingly to the widget (short press, long or maintained press)

  | Widgets | Short Left  | Short OK | Short Right | Long Left  | Long OK | Long Rightœ |
  |---|---|---|---|---|---|---|
  | Distance  |   | Widget Switch   |   |   |   |   |
  | Speed  |   | Widget Switch   |   |   |   |   |
  | Trip1/2  | -10m  |  Widget Switch   | +10m   | -100m  | Reset  | +100m  |
  | Av.Speed1/2 |   |  Widget  Switch  |   |   | Reset  |   |
  | Max Speed1/2  |   |  Widget  Switch  |   |   | Reset   |   |
  | StopWatch1/2  |   |  Widget  Switch  |   |   | Reset  |   |
  | Countdown  | +30s  |  Widget  Switch | Start  |   | Reset  |   |
  | Time  |   |  Widget  Switch  |   |   |   |   |

Note : Resetting is done for the all same data : resseting Trip1 is done at the same time on Av.Speed1, Max Speed1 and StopWatch1

Note : StopWatches start automtically after a few meters.

## Zoom Mode

In this mode, only waypoints are shown, no widget

![Zoom Mode](images/FR-zoom.jpg)

## Road Mode

In this mode, The RpiRoadbook acts as a dashboard. 4 screens are available (non customizable) : Day Trip1, Day Trip2, Night Trip1 and Night Trip2. To swithc from a screen to the next one, press 0,5s the OK button. A long press on OK resets the trip.

![Road Mode](images/EN-road.jpg)

## Service access

Soon...
