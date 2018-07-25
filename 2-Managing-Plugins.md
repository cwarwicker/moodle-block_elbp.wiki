Plugins appear on the student's ELBP as a series of boxes, which contain summary information and can be expanded to see more detailed information and edit them.

![](https://image.ibb.co/eo1ydd/5.png)


To edit an installed plugin, click on its "Settings" link in the list of plugins and you should be taken to its configuration page.

Every plugin has the same core settings at the top:

* Enable/Disable
* Plugin Title
* Header/Font Colour for the box (Student Profile does not have this setting)
* Email Alerts (If the plugin supports them)

Now let's look at the plugin-specific settings.

## 2.1 Core Plugins

All core plugins can be installed from the Plugins Configuration page and selecting "Core Plugins" from the drop-down in the "Install New Plugin" section at the top.

### 2.1.1 Student Profile

The Student Profile plugin sits at the top of the ELBP and displays information about the student as well as a Student Information area which the students can fill out like a kind of mini profile. Unlike all other plugins, it does not appear as a box, and cannot be added to a plugin group.

**Main : Extras**

The Extras section of the Main tab lets you choose whether some extra bits of information should be displayed on the profile.

**Profile Fields**

The Profile Fields tab allows you to add new fields that you want to be displayed on the students’ profiles. For example:
- Full name
- Address
- Contact Number
- Emergency Contact
- Emergency Contact Number
- Date of Birth
- Etc…

Each field can have a different Confidentiality level, to define who can and cannot see that field. For more information on Confidentiality levels, hover over the little help icon.

Here you can also choose whether or not the profile can be edited, as you may just want to use it to display data rather than have it changed by anyone.

**MIS**

The “MIS” tab allows us to choose whether or not this plugin uses the Moodle database, or if it draws data out of an external database, most probably your MIS/SIS system.

If you want to use the Moodle database you do not have to do anything on this tab, you can ignore it.

If you do want to draw data out of another system, the first thing you will need to do is to go back to the ELBP Configuration page, go to the MIS tab and create a new MIS connection (unless you have already created one you want to use) and assign it to the StudentProfile plugin.

Once you have assigned a valid MIS connection to the StudentProfile plugin, come back to the MIS settings and changed “Moodle Database” to “MIS” and save the settings, this will then load up additional MIS settings so that we can map our Plugin to the MIS data.

We should now see the next setting is “MIS Table/View Name”, here we need to define the name of the table or view we are going to be querying.

Next we can define any SQL we want to be executed after connecting, for example setting a particular charset if you need to. This is optional.

Next we need to choose how we are going to be looking up data when we load up a student’s ELBP. Are we going to be looking for their “username” or their “idnumber”?

Next we have the “MIS Field Mapping” section, where we can map our fields to those fields/columns in our external data source.

Firstly we have “ID”, this should contain a unique ID field in the defined table/view.

Then we have “Username”, this should contain either the student’s “username” or “idnumber” as defined in previous setting.
Then we have a mapping for each of the Profile Fields we set up.

For this example I have used the Profile Fields: “Full Name”, “Address” and “Date of Birth”.

So for the sake of example, let us assume I am connecting to another MySQL database that stores our MIS information. And the table I want to query is this:

![](https://image.ibb.co/iQFGyd/6.png)

The settings I would put into this page would be:

![](https://image.ibb.co/j7r6yd/7.png)

Then I would save these settings and run an MIS test at the bottom of the page.

If I were to then enter “dduck” as my username in the MIS test, it will run a query based on all the settings we have input to try and find all the information about a user with the username “dduck”, which for me would return:

```
Anon Object
(
[Full Name] => Daffy Duck
[Address] => 789 Some Road
Some Place
Some County
AB1 2CD
[Date of Birth] => 1926-01-13
)
```

However, the Date of Birth is not in a particular nice format, so let’s change that. This is where it becomes a little more complex and we have to start using the Field Functions and Aliases. You also have to know some SQL.

How this would work differs greatly depending on the type of database we are connecting to, however for this example we are using MySQL. So basically what we want to do is rather than just return the value in the “dob” field, we want to run it through a function first instead. In MySQL to convert a date into a different format we would use the DATE_FORMAT() function. For example if we do this in our MySQL database we can see how we can change the format:

![](https://image.ibb.co/dJAGyd/8.png)

So what we will do here is for the “Date of Birth” field, we will add that function call into the “Field Function” box, and then add an alias so we get both the original and the new versions:

![](https://image.ibb.co/mXYmyd/9.png)

Now let’s save those settings and run our MIS test again and see what results we get:

```
Anon Object
(
[Full Name] => Daffy Duck
[Address] => 789 Some Road
Some Place
Some County
AB1 2CD
[Date of Birth] => 13/01/1926
)
```

So you can see now we have the Date of Birth in a different format.

So if I now went to the ELBP of a user with the username of “dduck”, this is the data it would retrieve from the MIS system.

Also on this page we have an MIS Contact section. If we are allowing students to edit their profiles, but we are also using an MIS connection, we do not really want them to be able to directly UPDATE the MIS database, as this may cause problems. So instead what we can do is specify a user to be emailed with the details whenever a student updates their profile information, so they can then amend the MIS database.

Once you have finished setting up the Student Profile and made sure it is enabled, you should be able to see it has appeared on the ELBP when you view a student.

![](https://image.ibb.co/jHHUJd/10.png)


### 2.1.2 Targets

The Targets plugin is used so that students can have individual targets set for them to achieve.

**Main**

As well as the core options, under the main tab we have automation settings, which allow the target status to be set to achieved when the progress is changed to 100% and vice-versa, and a setting to integrate targets into the student calendars.

**Settings**

The “Settings” tab allows us to customise our Target Statuses, Attributes and Instructions. On installation of the plugin it should have created some default values for you, which you may wish to keep or you may wish to change.

The Target statuses allow you to define the status of each target, by default these options are “To Be Achieved”, “Partially Achieved”, “Achieved” and “Withdrawn”. There are some check boxes next to each status as well, which allow you to define which of these statuses should be considered “Achieved/Complete/Met”, which of these statuses should be ignored and won’t be checked for its deadline, nor will it be included in progress reports. And “List in Summary” means that the last 5 targets of this status will be listed on the student’s Target summary on the ELBP.

Attributes are done in the same way across any plugin which uses them, they are pieces of information you want to be stored against a given record (a target in this case). Our default values here should be: “Target Type” and “Target. For more information on plugin attributes, see that section of the wiki.

In the Targets plugin we also have the “Target Hover” setting, which lets us define which of our attributes is our main target content so that we can display it in tooltips from other plugins. By default this will be the “Target” attribute.

Then we have "Target Filter", which lets you filter targets by a particular attribute when viewing the expanded list.

And finally we have Target Instructions which is displayed at the top of the New Target form, as instructions for creating a new Target.

Once you have finished setting up your Plugin, you will need to add it to a Plugin Group and ensure it is enabled.

Then if you view a student’s ELBP, you should see the Targets plugin is now available.

![](https://image.ibb.co/bJqvw8/1.png)


### 2.1.3 Tutorials

The Tutorials plugin is used so that Personal Tutors can set Tutorial records for a student, recording what was discussed, any targets that were set, etc…

**Main**

As well as the core options, you can also choose how many tutorial records to show in the summary list.

**Settings**

The “Settings” tab allows us to define attributes to be included in Tutorials, so we can record whatever data we want. By default these will be set to: Tutor Comments and Student Comments. For more information on plugin attributes, see that section of the wiki.

Next we have the “Tutorial Hooks” section, which allows us to hook in data from other plugins. Supported hooks for Tutorials: Targets, Attendance (Avg/Total).

For example, if we have no hooks, when we set up a Tutorial it will just be a box for the date, a box for Tutor Comments and a box for Student comments. But if we enable the Hook to the Targets plugin, then we can add Targets specifically to that Tutorial (they will also appear in the Targets plugin box).

Finally we have the “Tutorial Instructions” for when people are setting up new Tutorials.

Once you have finished setting up your Plugin, you will need to add it to a Plugin Group and ensure it is enabled.

Then if you view a student’s ELBP, you should see the Tutorials plugin is now available.

![](https://image.ibb.co/b2MDio/2.png)


