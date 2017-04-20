### Welcome to the ww-canoe-kayak-slalom wiki!

First and most importantly, I would like to acknowledge the valuable support of:
* Fergus Coffee 
* Scott Shipley
* Lee Liebfarth
* Chris Hipgrave
* Zuzana Montagne
* Michael Montagne
* Todd Kaderabek
* Katie Dennis
* Matt Brandon
* Todd Bolyard
* All our great race volunteers 
* The U.S. National Whitewater Center (USNWC)
* Nantahala Racing Club (NRC)

Projects like this only exist because of external support. Many thanks to those who have supported this project. 

Proud to support JProfiler - http://www.ej-technologies.com/products/jprofiler/overview.html
![JProfiler](https://www.ej-technologies.com/images/product_banners/jprofiler_small.png)  JProfiler allows programmers to find performance bottlenecks, RAM allocation problems and much more.


WW Slalom is an Application Suite for timing, scoring, registration and results scoreboarding (HTML and native) of whitewater canoe/kayak slalom racing.

# A Canoe/Kayak Slalom Race Organizers Solution

Timing Hardware supported - Tag Heuer, Alge, and Microgate timing devices
Scoring
Registration
Real Time Results
Scoreboard Display
For more information, downloads, and screen samples go to website.





# Whitewater Canoe Kayak Slalom Application

This application is designed to simplify the Race Organizers and Volunteers job of running a race. It has simple features for use in Division 3/4 racing, and more advanced features for Division 2 through Premier Division racing.

### Releases

Currently BETA release code is available here:

### Downloads 
Send email paddle@tcgsport.com for current information.
(links no longer exist due to Google pulling support for Google Code)

### Minimum Requirements


* A computer - PC - Windows XP or better, Mac - OS X 10.5 or better, or any Linux
* Java 1.6 JVM or better
> To check if Java is already installed, go to a command line and type 'java -version'. If you get a response and the version is at least 1.6, then you meet the java requirement. Otherwise you can download java from Oracle here Java version 6 Java Runtime Environment

### Installation
Send email paddle@tcgsport.com for current information.
(TBD - due to Google pulling support for Google Code)


Click on the download link under Releases at the top of the page
Click on the link that says Downloads for Slalom App
Right click on the Current Stable Release link and select Download from the properties menu
Download the SlalomApp.jar and all .cmd (Windows) or .command (Mac/Linux) files
You may move and rename the folder where ever you like
Installation is complete

### Running the Applications

There is a Demo mode that runs a simulated race, this may be the easiest way to see how the system works. Under Windows run the RaceSimulation.cmd file and under Linux or Mac OS X run RaceSimulation.command. The Demo race will runs itself with a variety of windows open, and you will still be able to use the controls manually. You make interact and use any of the controls while the demo mode race is running.

There are 2 applications, SlalomApp.jar contains both programs, the main application which handles all configuration, timing, etc., and the remote SectionJudge application which handles scoring of penalties. SectionJudge functions can be done from SlalomApp for lower level races or where section judges do not have suitable hardware to run the SectionJudge application.

To run the main SlalomApp application simply double click on SlalomApp.jar or double click SlalomApp.command (Mac OS X or Linux). If this doesn't work in your environment try the command line:

java -jar SlalomApp.jar

To run a section judging stand alone application, use the SectionJudge.command (Mac OS X or Linux) or cut and paste this command line.

java -cp SlalomApp.jar com.tcay.slalom.UI.client.SectionJudgeClient

### Support

We will do our best to support you, give us a call : 01 919 724-8902, Teton Cay Group

You can help by supporting us by dropping an email to : paddle@tcgsport.com

### Features

* Simple User interface - Dynamic and Context Sensitive
* Integration of electronic timing equipment - Tag Heuer CP520/540, ALE Timy, Microgate (get model from Fergus)
* Realtime results

* Automatic configuration for timing equipment hardware interface
* Output to spectator / competitor scoreboard
* Manual backup or primary timing for up to 3 racers on course simultaneously
* Start list import
* Selectable reruns
* Manual time edit/adjustment
* Internationalization - National Language Support
* Section Judging input from multiple remote stations or a single station
* Configurable race parameters
* Judging Sections
* Visual indication of upstream gates
* ICF Penalty diagrams and codes
* Sample Screen Shots

### Race Configuration

http://tcay.com/SlalomApp/SlalomAppConfigurationScreen.png

The Race Configuration screen has typical information about a race, Name, Date, Location and total number of gates. It also has course configuration information about sections which is used to allocate gates to a section so that Section Judges are able to score only the gates assigned to them. Upstream Gates are selected in order to give the penalty result screens UI proper gate icons.

Advanced Options are those used either for demo purposes or for top tier races. They are described with tool tips popups when the user hovers over the control.

### Screen shot Race Configuration Screen

### Timing

![](http://tcgsport.com/SlalomApp/screenImages/TimingScreen.png)
http://tcay.com/SlalomApp/SlalomAppTimingScreen.png

### Screen shot from Timing Screen

The timing screen is divided into 3 sections plus a status bar at the bottom: * Start List - which has a picklist of all the entries that have not yet started the run. The first boat on the start list that has not yet started is automatically promoted to the Starting Block. This can be overridden by choosing from the Pick List Combo Box and pressing the Select Racer button

Starting Block has only 2 controls, Start button that starts the clock for the racer leaving the Starting Block and the DNS button indicating the racer Did Not Start (will not start this run).

Finish Line handles 3 racers simultaneously on the course and has 2 controls for each boat that has not yet crossed the finish, Finish which stops the clock for that associated boat, and DNF indicating the boat Did Not Finish. These buttons do not show for a boat once they have finished or DNF.ed.

![](http://tcgsport.com/SlalomApp/screenImages/StartEyeTriggered.png)

![](http://tcgsport.com/SlalomApp/screenImages/FinishEyeTriggered.png)

![](http://tcgsport.com/SlalomApp/screenImages/FinishEyeDisabled.png)

### Status Bar shows :

* IP address of the computer/device
* Which run number is currently taking place
* Indicators for Section Judging stations that are currently communicating via the network
* An indicator for electronic timing equipment status 
* A green LED that indicates when the Start Photo Eye has been triggered
* A red LED that indicates when the Finish Photo Eye has been triggered
* A blacked out LED that indicates the corresponding Eye has been disabled
* Clicking on the Start or Finish LED toggles enabling/disabling the input from the respective Eye.
* Clicking on the Icon for the timing box (TagHeuer shown) will present a list of start and finish impulses from the Photo Eyes

http://tcay.com/SlalomApp/SlalomAppTimingScreenPickList.png

### Screen shot from Timing Screen - Pick List for Entry to be placed in start block

Normally the Starting block is automatically propagated from the race's start list once a racer in the starting block starts. This picklist allows for starting racers out of order without DNSing them. This is useful in Division 3 and 4 races where it is not critical if racers start in order.

### Gate Judging

http://tcay.com/SlalomApp/SlalomAppSectionJudging.png

### Screen shot from Section Judging Screen

Section Judge screen is designed to be used on-station at the section, but can also be used from a central Race Control station. In the latter case each section can have a window to allow selecting of penalties as they are called in (sometime out of sequence), or all sections can be scored at once in a single window. The former method makes it easier to track when all gates have scored for a boat.

With the Advanced Option for Use ICF Penalties is enabled, penalties will be marked with appropriate codes for 50s and diagrams for touches TBD - WIP. See the Letter in parenthesis next to the 50. This is selected from *ICF Missed Gate Codes*.

http://tcay.com/SlalomApp/SlalomAppSectionJudgingPickList.png

Screen shot from Section Judging Screen Boat Selection Pick List

The picklist shows Boats that have already been scored from the section with a red background, and those that remain to be scored with a green background. The boat selection list will default to the first boat in the section that has not been scored.

### ICF Missed Gate Codes

http://tcay.com/SlalomApp/SlalomAppICFMissedGateCodes.png

Screen shot from Section Judging ICF Missed Gate codes

### Demo Mode

http://tcay.com/SlalomApp/SlalomAppDemoRaceDesktop.png

A Demo Mode Race with all windows running on a laptop

http://tcay.com/SlalomApp/SlalomAppOnXPunderOSX.png

A Demo Mode Race running under MS Windows (in VirtualBox on MacBook Air)

### Internationalization

SlalomApp is enabled for international use with NLS (National Language Support), sample screen is here:

http://tcay.com/SlalomApp/SlalomAppConfigurationi18n.png

