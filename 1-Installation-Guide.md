The following instructions are aimed at the Moodle administrators who will be installing the ELBP block and the other blocks that come packaged with it.

## 1.1 System Requirements

|      Setting  |      Value    | 
| ------------- |:-------------:|
| Moodle Version     | 3.1, 3.2, 3.3, 3.4 |
| PHP Extensions     | [fileinfo](http://php.net/manual/en/ref.fileinfo.php) |
| PHP Settings/Modules | `mod_rewrite enabled` `php short tags enabled`      |

In addition to these requirements, if you wish to make connections to external databases (MIS connections), you will need to ensure your server has the required extensions to do so. Once you have installed the block, you will see a list (on the MIS settings page) of the extensions you will need for various different database connections.


## 1.2 The Blocks

This github repository contains only the core ELBP block, but the Electronic Learning BluePrint is also a package, which contains several other plugins. These can be found in their own github repositories.

**ELBP**
This is the core ELBP block which holds all the functionality to use the ELBP.

**[ELBP_TIMETABLE](https://github.com/cwarwicker/moodle-block_elbp_timetable)**
The elbp_timetable block is a plugin of the core ELBP block. Within the ELBP it will show a student’s timetable in a grid format, with options to look at a Daily view, Weekly view, Monthly view or Yearly view. The block itself can also be added to a page, which will show the student’s lessons that day, as well as a link to view their full timetable.

This block itself is not required if you do not want to use it.
This block **requires** the ELBP block in order to function.

[BC_DASHBOARD](https://github.com/cwarwicker/moodle-block_bc_dashboard)
The bc_dashboard block is a separate block which is bundled with the ELBP. If it is installed, some of the ELBP functionality will be overwritten to use the dashboard instead. For instance it will override the “My Students” list, and use a nicer looking one in the Dashboard with more functionality. This block also allows you to create your own custom reports, bringing in pretty much any data from the ELBP and its various plugins.

This block is **required **in order for the ELBP block to function.

## 1.3 Installing the Block(s)

Each block has their github repository, with installation instructions. So please follow those.


## 1.4 Setup

On installation of the ELBP, 4 new roles should be created within your system:

elbp_frontpageteacher - This role is used if you want to add the ELBP block to your Moodle frontpage, so we can determine who is a student and who is a teacher. If you wish to use this role, the users should be assigned in the frontpage context.

elbp_personal_tutor - This role is used to assign staff members to individual students in a mentor/mentee relationship.

elbp_addsuptutor - This role is used to assign staff members to individual students in a additional support tutor/tutee relationship.

elbp_manager - This role is used to define users who should have access to the ELBPs of every student in the system. If you wish to use this role, the users should be assigned in the frontpage context.


## 1.4.1 Main Configuration

These settings allow you to customise the main settings of the block, such as its display name, as some institutions may have been using blocks previously called “Personal Learning Plan” or “Individual Learning Plan”, etc… so they may wish to rename this block to avoid confusion amongst their staff and students.

The next setting allows you to turn gradients on or off, this is just a minor styling choice on the ELBP. Without gradients will just use solid colours.

Next is the alerts configuration. This allows us to enable or disable email alerts within the ELBP system. If they are enabled, staff will be able to set up customised alerts which they want to receive, for example they may want an alert when Student X misses a target deadline, or when any student on Course Y has their attendance drop below 90%.

Lastly we have the Student Progress Bar configuration, where you can enable/disable the Student Progress Bar, which is like a traffic light system, where you can define colours and titles and assign students to a colour.

## 1.4.2 Environment

The Environment page is currently only available if you are using a MySQL database. It will show you some details about your Moodle server and your installation of the ELBP block.

The first section “PHP Extensions” will list any additional PHP extensions which are required by any of the plugins you have installed, and whether or not you have them installed on your server.

![](https://image.ibb.co/mEsDdd/ss1.png)

The second section lists all the database tables in the ELBP, the number of records in them and the size, so that you can keep an eye on them to see if they are getting too large at any point. If a table is highlighted red there is a problem with it, which you should be able to view by hovering over the red icon to the right. This will probably just be something like the table doesn’t have any indexes.

![](https://image.ibb.co/my38By/2.png)


## 1.4.3 Settings Configuration

These general settings allow you to define system settings for the ELBP.

Firstly you have the Academic Year setting. Rather than archive off old data at the end of each year, you can simply set the start date of the current academic year, and then all data (where possible) before that date is hidden. (This can be over-written by individual plugins in their own Settings).

Next you should see four roles: Front Page Teacher, Personal Tutor, Additional Support Lecturer and ELBP Admin. These should already be filled out for you with the roles automatically created, but if you want to define your own roles ro use instead, you can update which ones to use here.

Next we have the specific course categories setting. If you only want courses from certain categories to show up in student course lists (e.g. Attendance, Course Reports, etc...), you can choose those categories here and courses in any other categories will not be included in the ELBP.

Alternatively, next we have the exclude courses setting. If you have any courses that you do not want to show up in student course lists (e.g. Attendance, Course Reports, etc...) that students may be on (e.g. you may have an “All_Students” course or any number of other generic courses), then you can exclude them by course ID here. 

Next is the appearance section, where you can choose which moodle theme layout to use (it is highly recommended to use one with a full page width and no blocks). You can also choose where the ELBP dock should be on the screen and upload your own logo to appear on printable pages.

Finally, if you have written your own user guides for staff and/or students, you can upload them here and they will appear on the block for them to download.
