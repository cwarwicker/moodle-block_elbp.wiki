# 1 Installation Guide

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


1.4.1 Main Configuration



