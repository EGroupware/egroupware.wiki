## Using SmallPART with a LMS (Moodle, OpenOLAT, ...)

SmallPART courses can be embedded into a LMS (Learning Management System) like Moodle or OpenOLAT using the LTI standard 1.1 or 1.3.

### Moodle

> The registration of smallPART requires a Moodle administrator!

* [Moodle external tool documentation](https://docs.moodle.org/310/en/External_tool)
* recommended is to use LTI 1.3 which allows to create SmallPART as external tool for the whole Moodle installation
* for Moodle < 3.10 you have to use the [manual registration](https://github.com/EGroupware/egroupware/wiki/smallPART-old-Moodle-LTI)

* Moodle 3.10+ support automatic registration using the following URL: ```https://example.org/egroupware/smallpart/```
![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/MoodleLTIautoRegistration.png)

* you need to replace ```example.org``` with your own EGroupware Domain and for EGroupware Cloud hosting use ```egw``` instead of ```egroupware``` for the path, then click on [Add LTI Advantage]
![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/MoodleLTIautoRegistration-done.png)

* then you need to activate the automatic registration in Moodle by clicking on [Activate]:
![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/MoodleLTIactivateRegistration.png)

<details>
  <summary>you can check the full configuration details in Moodle using the gear icon</summary>

![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/MoodleLTItool.png)
</details>

* Activation in EGroupware (Admin > Applications > smallPART > LTI configuration) by unchecking **Disabled** and [Save]:

![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/EGroupwareLTIactivateRegistration.png)

* Now you're ready to add a smallPART course and/or video as an activity to a Moodle course

![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/MoodleLTIaddActivity.png)

![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/MoodleLTIaddExtTool.png)

* [Select content] allows to interactive select a course and video
![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/MoodleLTIcontentSelection.png)

* SmallPART video in Moodle (screenshot is from a teacher with rights to edit courses!)

![](https://raw.githubusercontent.com/wiki/EGroupware/egroupware/pics/SmallPARTinMoodle.png)



