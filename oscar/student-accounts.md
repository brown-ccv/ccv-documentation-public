# Oscar accounts for instructional use

{% hint style="info" %}
This information below is intended for **instructors**. If you are a student or a workshop participant, reach out to your instructor for more details
{% endhint %}

CCV provides access to HPC resources for classes, workshops, demonstrations, and other instructional uses. In general, the system is available for most types of instructional use at Brown where HPC resources are required, and we will do what we can to provide the resources necessary to help teach your class. We do ask that you follow these guidelines to help us better support your class.

Most of the information below is intended for classes that last for more than a few weeks. If you need HPC resources for a shorter workshop, please refer to more details under [Class Guest Accounts](student-accounts.md#class-guest-accounts).

## Account Requests and Software Needs <a href="#account-requests-and-software-needs" id="account-requests-and-software-needs"></a>

Class instructors should email `support@ccv.brown.edu` with the following information at least two weeks before the start of the semester or class.&#x20;

1. **Course information:**
   * Course number
   * Semester
   * Course start date (optional)
2. **Class Attendee details:** Include the following details for all students, TAs and instructors
   * Brown username _(required)_
   * Full name
   * Brown email address
3. **Software Requests**: Any custom or specific software must also be requested two weeks in advance. Before submitting, an instructor or TA must ensure the software is properly licensed, tested, and verified to work.

In addition to this email, all participants must request an Oscar account, as the form includes a mandatory Data Security Attestation. Please send the following instructions to all class participants:

> Instructions to complete the form:
>
> 1. Visit the [ CCV New User Account](https://brown.co1.qualtrics.com/jfe/form/SV_0GtBE8kWJpmeG4B) request page.
> 2. Click the radio button on the **Data Security Attestation** page and click **Next** .
> 3. &#x20;Select the first option, **Exploratory Account with PI** , and click **Next** .
> 4. Enter the details below in the form and click **Next** .
>    * **Research Group/Department** : \<course-number>
>    * **Advisor or PI Name** : \<course-number>
>    * **Advisor or PI's Email Address** : \<course-number><a href="mailto:eeps1400@brown.edu" target="_blank">@brown.edu</a>
> 5. Select the **I Accept** radio button.

For example, if the course number is PHYS 1234, the \<course-number> should be phys1234

When we receive an account request from a participant, we will verify that they are on the class roster before creating their class account. If students register or drop out of the class at a later date, please send us the updated roster as soon as possible.

## Usage Expectations and System Utilization <a href="#usage-expectations-and-system-utilization" id="usage-expectations-and-system-utilization"></a>

Unless prior arrangements are made, student class accounts will have the same priority and access as free accounts on the CCV system. Access can be provided to specialized hardware or higher cores if needed provided it does not impact research use of the CCV systems. Be aware that usage of the CCV system is unpredictable, and high utilization of the system could impact a student's ability to finish assignments in a specific time period.

We will set up the following for your class:

* **Unix-group**: We will create a Unix group named `ccv-<coursenumber>`  and add all class participants to it.
* **Data directory**: We will create a shared class directory at `/oscar/data/class/<coursenumber>`. Members of the Unix group will have read access to this directory, while other Oscar users will have no access (`POSIX` permissions `drwxr-s---`). This directory will contain two subdirectories:
  * **`shared`**: Intended for distributing course materials or class-specific software environments. Students will have read access to this directory, while instructor will have write access.
  * **`students`**: All members of the Unix group will have write access to this directory, allowing students to create their own subdirectories for coursework.

After the semester ends, we will delete the contents of the class directory and remove all members from the Unix group. Instructors may request that we retain the `shared` directory if it is needed for future semesters.

We also encourage instructors to give an overview of the system and discuss computing policies before students use the system. CCV can provide resources (slides, documentation and in class workshops) to help prepare students to use HPC system. CCV staff are always available to meet directly with instructors and TAs to help prepare for classes and help setup specific software or environments for the class.

## Support <a href="#support" id="support"></a>

It is expected that any class being taught using CCV resources will have its own TA. The TA should be the first line of support for any problems or questions the students may have regarding the use of the CCV system. CCV staff may not know specifics about how to use or run the programs the class is using, and can’t provide direct support to students for that software.

## Class Guest Accounts <a href="#class-guest-accounts" id="class-guest-accounts"></a>

CCV will provide limited duration guests accounts that are custom tailored for the class use of the system. These accounts will have a username of `ccvws###`, and each account is associated with an individual student, instructor, or TA. Guest accounts are temporary and are only active for the duration of the class, and are deactivated at the conclusion of the semester/workshop. Account data is kept intact on our system for one semester after the conclusion of the class, and is then permanently deleted from the CCV system.

{% hint style="success" %}
To request student accounts for a course, please contact us by emailing **support@ccv.brown.edu**.
{% endhint %}
