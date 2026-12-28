---
layout: post
title: Adele | Google Apps Script, Gmail & Google Calendar
date: 2026-10-21
categories: Automation
---

# Project Overview

This project involved developing an automated deposit-tracking workflow using Google Apps Script, Google Sheets, Gmail, and Google Calendar.

The goal was to reduce the amount of manual work involved in tracking customer deposits, identifying corresponding appointments, and maintaining accurate records across multiple business locations.

The system was designed to process incoming e-transfer notifications, extract relevant information, compare it against calendar appointments, and update a centralized Google Sheets tracker.

**Technologies used**
- Google Apps Script
- Google Sheets
- Gmail API / Advanced Gmail Service
- Google Calendar API / Advanced Calendar Service
- JavaScript
- Google Cloud OAuth scopes and permissions

**Locations supported**
- North York
- Downtown

---

# Timeline

**October 2026**
- Built the first North York tracker, then backfilled older receipts
- Added Calendar testing notes and combined North York and Downtown into one sheet
- Changed the review workflow several times based on daily use

**November 2026**
- Changed the Calendar note to the "WRITTEN FROM DEPOSIT TRACKER" format
- Ran into refreshes that timed out or overwrote newly pasted links

**December 2026**
- Changed regular refreshes to check only the previous 24 hours of emails
- Moved the daily refresh to 4:00 AM
- Added rechecking of today's and future appointments to restore missing deposit notes

---

# Development Process

## October 21, 2026 | Initial Problem Identification

The first step was identifying the manual workflow that needed to be automated.

- Incoming e-transfer notifications were received through Gmail.
- Deposit information needed to be recorded in Google Sheets.
- Each deposit had to be associated with the correct customer appointment.
- Appointment information was stored separately in Google Calendar.
- Staff needed a way to identify deposits that could not confidently be matched to an appointment.

**Problems identified**
- Manually reviewing every incoming email was time-consuming.
- Deposit records and appointment information were stored in different Google services.
- Matching deposits to appointments could be difficult when customer information was incomplete or inconsistent.
- Uncertain matches needed to be reviewed instead of being automatically assigned.
- Records needed to remain organized as new deposits arrived.

**Initial objective**

Create a centralized tracker that could connect information from Gmail, Google Sheets, and Google Calendar while minimizing manual data entry.

## October 21, 2026 | Designing the Data Collection Workflow

The next step was determining how information would move between the different Google services.

**Workflow**

1. Search Gmail for incoming e-transfer notifications.
2. Extract relevant information from each email.
3. Identify the deposit amount, transaction date, customer information, and receipt ID where available.
4. Check whether the deposit already exists in the spreadsheet.
5. Add new deposits to the appropriate location's tracker.
6. Search Google Calendar for a corresponding appointment.
7. Populate appointment information when a sufficiently reliable match is found.

**Important design decision**

The script needed to avoid creating duplicate records.

Instead of blindly importing every matching email, the workflow used existing transaction information, such as receipt IDs, to help identify deposits that had already been processed.

This made repeated refreshes safer and allowed the tracker to be updated without continuously recreating existing entries.

## October 22, 2026 | Gmail Integration and Email Processing

Google Apps Script was used to automate Gmail searches and retrieve deposit notifications.

The email-processing workflow was designed to:

- Search for relevant e-transfer emails.
- Extract transaction information from email content.
- Identify the transaction date and deposit amount.
- Capture receipt identifiers when available.
- Determine which business location the deposit belonged to.
- Compare extracted information against existing spreadsheet records.

**Processing strategy**

The first version imported older emails. A later rebuild backfilled deposits from November 24.

The workflow was later refined to use a rolling 24-hour email window based on the previous refresh period.

This reduced unnecessary processing and made ongoing updates more manageable.

**Important consideration**

Email content is not always perfectly consistent. The extraction process therefore needed to account for variations in formatting and incomplete information rather than assuming every notification would have identical content.

## October 23, 2026 | Google Sheets Integration

Google Sheets served as the centralized deposit database and review interface.

The tracker was designed to maintain separate records for the North York and Downtown locations.

**Information tracked**
- Deposit amount
- Transaction date
- Receipt ID
- Customer information
- Appointment date
- Appointment time
- Staff member
- Service information
- Google Calendar event link
- Tax payment status
- Staff notes
- Review status

**Data organization**

The spreadsheet needed to remain readable even as new transactions were imported.

The intended organization evolved to include:

- New deposits being added automatically.
- Appointment information being populated when available.
- Most recent appointment dates appearing first.
- Unmatched or uncertain records remaining visible for staff review.
- Manually resolved records being moved out of the review section.

The spreadsheet was not simply intended to store transaction data. It also needed to function as an operational interface for identifying and resolving incomplete records.

## October 24, 2026 | Google Calendar Integration and Appointment Matching

One of the more challenging parts of the project was connecting incoming deposits to the correct calendar appointments.

Gmail and Google Calendar contained related information, but they were not necessarily structured in the same way.

The script therefore needed to compare available customer and appointment information to identify potential matches.

**Matching workflow**

1. Retrieve relevant calendar events.
2. Search appointments within the appropriate date range.
3. Compare available customer information against deposit information.
4. Identify potential appointment matches.
5. Populate appointment details when the match was sufficiently reliable.
6. Leave uncertain matches for manual review.

The calendar search window was expanded beyond the immediate email-processing period to account for appointments scheduled further into the future.

**Matching considerations**

- Customer names might not match perfectly.
- Multiple appointments could have similar customer information.
- A deposit might not have an identifiable appointment.
- Appointment information could change after the deposit was received.

**Important design decision**

The system should not automatically assign an appointment when the available information was insufficient.

An incorrect match could be more problematic than leaving a record unresolved.

For that reason, uncertain matches were designed to remain highlighted in yellow for manual review.

## October 27, 2026 | Building a Manual Review Workflow

Automation could handle straightforward cases, but not every deposit could be confidently matched.

I therefore developed a review process that allowed staff to resolve incomplete records without relying entirely on the script.

**Review indicators**
- Yellow highlighting indicated a record requiring attention.
- Unmatched deposits remained at the top of the tracker.
- Staff could manually add an appointment link.
- Staff could mark a deposit as reviewed when no appointment link was available.
- Staff notes could also be used to document manual decisions.

**Manual resolution workflow**

1. Identify a highlighted deposit.
2. Review the transaction information.
3. Locate the corresponding appointment if one exists.
4. Paste the appointment's Google Calendar link into the tracker.
5. Populate the associated appointment information.
6. Clear the review indicator.
7. Return the resolved record to the regular sorted list.

For deposits that did not correspond to an appointment, staff could mark the record as reviewed or add a note.

This created a distinction between automated processing and human-confirmed decisions.

## November 16, 2026 | Calendar Notes and Deposit Documentation

Another requirement was ensuring that the deposit information was also documented directly in the corresponding Google Calendar event.

The goal was to make deposit information accessible without requiring staff to open the spreadsheet.

The desired calendar note format was:

    WRITTEN FROM DEPOSIT TRACKER
    Deposit $100 EMT (date)
    Tax $13 paid
    Receipt ID: [receipt ID]

If tax had not been paid, the note would instead indicate:

    Tax not paid

**Planned update workflow**

- Automatically matched appointments would receive deposit information.
- Manually linked appointments would also trigger an attempt to update the calendar event.
- Existing deposit notes needed to be checked before writing new ones.
- Duplicate notes needed to be avoided.
- Current and future appointments could be rechecked for missing deposit documentation.

**Important consideration**

Calendar descriptions can be modified by other integrations or workflows.

For example, another scheduling integration could potentially overwrite an event description. This meant that the tracker needed to consider how to restore missing deposit information without creating duplicate entries or overwriting unrelated calendar content.

## December 11, 2026 | Scheduling and Automated Refreshes

Once the main workflow was established, the next objective was reducing the need for staff to manually run the script.

Google Apps Script time-driven triggers were used to schedule recurring updates.

The refresh schedule was refined to run at approximately 4:00 AM Toronto time.

**Scheduled workflow**

1. Start the scheduled script.
2. Search Gmail for deposits within the configured processing window.
3. Identify transactions that have not already been imported.
4. Update the appropriate location's spreadsheet.
5. Retrieve relevant calendar appointments.
6. Attempt to match new deposits.
7. Update appointment information when appropriate.
8. Identify records requiring manual review.
9. Check for missing calendar deposit notes.
10. Preserve existing records and review decisions.

The rolling processing window helped reduce unnecessary historical email searches while allowing new transactions to be imported regularly.

## December 23, 2026 | Troubleshooting and Reliability

During development, several issues highlighted the importance of handling failures across integrated services.

**1. Google Calendar authorization errors**

Some calendar operations returned permission-related errors, including insufficient OAuth scopes.

This demonstrated that enabling an advanced Google service alone does not necessarily provide every permission required for an operation.

The OAuth authorization configuration and requested scopes also needed to be reviewed.

**2. Google Apps Script execution errors**

Some operations encountered generic Google server errors.

This reinforced the need to avoid assuming that every external service call would succeed.

**3. Concurrent execution**

Multiple script executions could potentially overlap.

A locking mechanism was considered to prevent simultaneous refreshes from modifying the same spreadsheet records.

**4. Calendar update failures**

A failed Calendar write should not automatically invalidate a deposit record or undo a manual review decision.

The spreadsheet needed to remain the primary tracking record even when a secondary calendar operation failed.

**5. Existing record preservation**

Repeated refreshes should not reopen records that staff had already reviewed simply because an appointment changed or a calendar operation failed.

This became an important reliability requirement.

---

# Final Workflow

The overall system can be represented as the following process:

    Gmail
      |
      v
    Search for e-transfer notifications
      |
      v
    Extract deposit information
      |
      v
    Check existing Google Sheets records
      |
      v
    Is this a new deposit?
      |
      +---- No ----> Preserve existing record
      |
      +---- Yes ---> Add deposit to tracker
                         |
                         v
                   Search Google Calendar
                         |
                         v
                  Is there a reliable match?
                         |
                  +------+------+
                  |             |
                 Yes            No
                  |             |
                  v             v
           Populate details   Highlight for review
                  |             |
                  v             v
           Update Calendar   Manual staff review
           deposit note          |
                  |               v
                  |         Add appointment link,
                  |         checkbox, or staff note
                  |               |
                  +-------+-------+
                          |
                          v
                  Maintain sorted tracker
                          |
                          v
                  Next scheduled refresh

---

# Key Technical Concepts Demonstrated

**1. API integration**

Connected multiple Google services through Google Apps Script, allowing information to move between email, spreadsheet, and calendar systems.

**2. Data extraction**

Processed semi-structured email content to retrieve relevant transaction information.

**3. Record correlation**

Compared information from independent data sources to associate deposits with calendar appointments.

**4. Duplicate prevention**

Used existing transaction records and identifiers to reduce duplicate imports during repeated executions.

**5. Exception handling**

Separated confidently matched records from uncertain records requiring human intervention.

**6. Data integrity and traceability**

Maintained receipt identifiers, transaction information, appointment references, and staff notes to support record verification.

**7. Workflow automation**

Used scheduled triggers to reduce repetitive manual tasks and maintain an ongoing processing cycle.

**8. Access control and authorization**

Worked with Google Apps Script permissions, advanced services, and OAuth scopes to support interactions with external Google services.

---

# Challenges and Lessons Learned

This project demonstrated that automating a workflow involves more than simply connecting APIs.

A successful implementation also needs to account for incomplete information, inconsistent data, duplicate records, changing appointments, permission errors, and failed external service operations.

Some of the most important lessons were:

- Automated matching should not be treated as reliable when the available information is ambiguous.
- Manual review is an important part of workflows involving potentially incorrect data associations.
- Repeated script executions should be designed to preserve existing records.
- External API failures should not unnecessarily invalidate information already stored in the primary database.
- Calendar updates should account for existing descriptions and possible conflicts with other integrations.
- A centralized tracker should make unresolved records easy to identify and investigate.

---

# Relevance to Digital Forensics and Incident Response

Although this project was developed to automate a business workflow rather than conduct a forensic investigation, several of its technical concepts overlap with digital forensics.

**Data correlation**

The workflow compared information from Gmail, Google Sheets, and Google Calendar to identify relationships between records.

**Data integrity**

Receipt IDs and appointment links made it possible to trace each record back to its source, much like documenting where a piece of evidence came from.

**Verification**

A script reporting a successful write did not guarantee the note was still there later. Checking the actual result mattered.
