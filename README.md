# Evidence Timeline --- User Guide and Instruction Manual

**Purpose:** This guide explains how to use the Evidence Timeline
application to organize military service history, service events, VA
disability issues, supporting records, and a chronological evidence
package.

**Important Disclaimer** The application is a local organizational tool. 
It does not submit a VA claim, determine eligibility, establish a medical
diagnosis, or replace advice from an accredited Veterans Service
Officer (VSO), claims agent, or attorney.

------------------------------------------------------------------------

## 1. What the application does

The application brings four related records together:

1.  **Service chronology (The Evidence Timeline):** dates of service, duty stations, sea
    service, hazardous duty, medical events, rates/ratings, collateral
    duties, and proof files associated with those events.
2.  **VA issue records (The Issue Tracker):** one editable record for each injury, illness,
    condition, or other issue you want to document, including onset,
    symptoms, functional impact, service relationship, treatment,
    medication, and evidence links.
3.  **Hazardous Exposure List (The Toxic Exposure Tracker):** a single source list of all Potential
    exposures to hazardous materials or sources.
4.  **VA SHA** the same questions on the actual VA SHA is here.  You will
    eventually have to answer these questions during the VA process.
	
Additionally, the application ties each of these records to factual
documentation through the use of a **Evidence PDF Library** and references
placed in each record.

A useful way to think about the application is:

-   The **Evidence Timeline** answers: *Where was I, what was I doing, and what
    happened during my service?*
-   The **Issue and Toxic Exposure Trackers** answer: *What is the condition, when did it
    begin, how does it affect me, what is its relationship to service,
    and what evidence supports the account?* 
-   The **Evidence PDF Library references** answer: *Where can I find the document that
    supports a particular event or field?*
-   The **VA SHA** ties all of this together to something the VSO can use to help you submit
    your claim.

**Treat this application as a living record that needs updated regularly as you
  learn more and gather more evidence**

------------------------------------------------------------------------

## 2. Before you begin

### 2.1 Gather your records

You do not need every record before starting. Begin with what you have
and add to it as you obtain more information.

Useful source material may include:

-   DD-214s and other separation documents.
-   Service records and personnel history.
-   Orders, transfer records, evaluations, and qualification records.
-   Sea-service, deployment, duty-station, and hazardous-duty records.
-   Service treatment records and civilian medical records.
-   Imaging reports, test results, specialist notes, and operative
    reports.
-   Medication lists and treatment histories.
-   Profiles, limited-duty documentation, and accommodation records.
-   Statements from people who witnessed an event or observed symptoms.
-   Your own dated notes describing symptoms, limitations, and changes
    over time.

Use the actual records as the authority for dates, names, and facts. If
you are uncertain about a date, identify it as approximate in your notes
rather than presenting a guess as exact.

### 2.2 Create a stable evidence folder

A practical folder structure makes it easier to maintain file links and
find documents later. For example:

``` text
VA-Evidence/
├── 00-Service-Records/
├── 01-Personnel-and-Orders/
├── 02-Duty-Stations-and-Deployments/
├── 03-Medical-Service-Records/
├── 04-Post-Service-Medical/
├── 05-Statements-and-Lay-Evidence/
├── 06-Exposure-and-Hazard-Records/
├── 07-Issue-Specific/
│   ├── Ankle/
│   ├── Hearing/
│   └── Knee/
└── 99-Exports-and-Backups/
```

You can use a different structure. The important point is to keep the
files in a location that will be easy to locate important files when
building references or attempting to find them later on.

### 2.3 Use descriptive file names

Prefer names that explain what a document is and when it applies. For
example:

``` text
2014-06-12_Duty-Station-Orders.pdf
2018-03_Service-Treatment-Record_Ankle.pdf
2022-11-04_Orthopedic-Consult.pdf
2024-02-15_Hearing-Test.pdf
```

Avoid names such as `scan001.pdf`, `document-new.pdf`, or `final2.pdf`
when a more descriptive name is possible.

**File Names are not changeable in the application and are displayed with
there names in the final printed products, name them something unique and
professional.**

------------------------------------------------------------------------

## 3. Navigating the application

### 3.1 Main toolbar

The toolbar is available at the top of the application.

  -----------------------------------|-----------------------------------
  Control                            |What it does
  -----------------------------------|-----------------------------------
  **+ New Issue**                    |Creates a blank issue record and
                                     |opens its editor.
  -----------------------------------|-----------------------------------
  **Save Issue**                     |Explicitly saves the current issue
                                     |data to this browser's local
                                     |storage. The application also saves
                                     |field changes automatically.
  -----------------------------------|-----------------------------------
  **Export JSON**                    |Downloads a backup containing the
                                     |issue records and service timeline
                                     |data. Use this regularly.
  -----------------------------------|-----------------------------------
  **Import JSON**                    |Loads a previously exported
                                     |application backup. Importing
                                     |replaces the currently loaded issue
                                     |and timeline data with the contents
                                     |of that backup.
  -----------------------------------|-----------------------------------
  **Clear All**                      |Deletes all issue records, timeline 
									 |entries, exposure entries and VA SHA 
									 |entries from the browser's local 
									 |storage after confirmation. Do not 
									 |use this as a routine cleanup tool.
  -----------------------------------|-----------------------------------
  **VA Form**                        |Opens the VA SHA form wizard for 
                                     |viewing and filling out.
  -----------------------------------|-----------------------------------
  **Toxic Exposures**                |Opens the Toxic Exposures tracker.
  -----------------------------------|-----------------------------------
  **Evidence PDF Library**           |Opens the Evidence PDF Library For
									 |tracking PDFs used as proof in your
									 |record.
  -----------------------------------|-----------------------------------									  
  **Backup (ZIP + PDFs)**            |Exports all PDF files and your record
                                     |data into a ZIP file for later recovery.
  -----------------------------------|-----------------------------------
  **Restore ZIP**                    |Inports a ZIP file in the format previously
                                     |exported by this program.
  -----------------------------------|-----------------------------------
  **Manage Service Timeline**        |Opens the service entry/exit dates,
                                     |event list, and timeline proof-file
                                     |manager.
  -----------------------------------|-----------------------------------
  **Export Timeline**                |Opens the browser print dialog for
                                     |the timeline only.
  -----------------------------------|-----------------------------------
  **Export Issue List**              |Opens the print dialog for a
                                     |concise summary of all issue
                                     |records.
  -----------------------------------|-----------------------------------
  **Export Selected Issue**          |Prints the currently selected issue
                                     |as a display copy. It is enabled
                                     |only when an issue is open.
  -----------------------------------|-----------------------------------

The application displays a reminder that changes are saved automatically
in the current browser.

### 3.2 Main tabs

-   **Evidence Timeline:** displays the master chronology.
-   **Issue Tracker / Evidence:** displays the issue list and the editor
    for the selected issue.
-   **Toxic Exposures:** displays the toxic exposure list.

### 3.3 Issue list and search

The left-hand panel lists the issue records you have created. Select an
issue to open it. Use the search box above the list to filter by the
issue name, issue category, or body location.

The color of an issue card is a rough visual indicator based on whether
key sections have proof documents attached to them. It is not a VA rating, 
probability of approval, or official assessment of claim strength.

Use the delete control on an issue card only when you intend to remove
that issue record. Export a JSON backup before deleting records.

------------------------------------------------------------------------

## 4. Building your service timeline

### 4.1 Set your service dates

1.  Select **Manage Service Timeline**.
2.  Enter your **Service Entry Date**.
3.  Enter your **Service Exit Date**.
4.  Add your service events.
5.  Select **Save Timeline**.

The service entry date anchors the main timeline when it is available.
The service exit date is shown as a marker. If you have recorded events
after the service exit date, the displayed timeline extends to include
those later events; the exit marker remains at the actual exit date.

The timeline displays calendar-year tick marks. Records dated before the
service entry date are shown separately as pre-service records.

### 4.2 Add a service event

1.  Open **Manage Service Timeline**.
2.  Select **+ Add Event**.
3.  Click the new event row to edit it.
4.  Enter a clear event name.
5.  Choose the event type.
6.  Enter the start date and end date.
7.  If the event type is **MOS/COLLATORAL/Rate**, select the relevant
    code from the code list.
8.  Select **Save Timeline** when you are finished.

The current event types are:

  -----------------------------------|-----------------------------------
  Event type                         |Typical use
  -----------------------------------|-----------------------------------
  **Sea Service Time**               |A period assigned to a ship or
                                     |other sea-service activity.
  -----------------------------------|-----------------------------------
  **Hazardous Duty time**            |A period of hazardous duty or a
                                     |specific hazardous assignment.
  -----------------------------------|-----------------------------------
  **Duty Station**                   |A shore command, installation, or
                                     |other duty assignment.
  -----------------------------------|-----------------------------------
  **Medicine**                       |A medical event or period of
                                     |treatment that belongs in the
                                     |service chronology.
  -----------------------------------|-----------------------------------
  **MOS/COLLATORAL/Rate**            |A Navy rating, officer code,
                                     |qualification, watch, NEC-like
                                     |entry, or collateral duty
                                     |represented in the code list.
  -----------------------------------|-----------------------------------

Use the event name to make the record specific. For example,
`USS Example — Communications Department` is more useful than
`Sea Duty`. Where applicable, use the dates shown on orders or other
official records.    

For a period, enter both a start and end date when known. The Field 5
issue cross-reference uses the event's start and end dates to determine
whether the event was active on the injury/onset date.

### 4.3 Edit or remove a service event

-   Click an event row to open its editable controls.
-   Change its name, type, dates, or selected code.
-   Click the row again to close its editor.
-   Do not worry if the form fields scroll to the right past the row, 
    just input as necessary and continue.
-   Use the delete control only when you intend to remove that event.
-   Select **Save Timeline** to save the service entry/exit dates and
    event changes.

The event list is displayed in start-date order, oldest first. Events
without a valid start date appear after dated events. The display sort
does not itself change the underlying event records.

### 4.4 Add proof files to a timeline event

Timeline proof files are managed separately from issue proof files.


#Part 1: Add PDF to library.#
1.  Click top menu option labeled **Evidence PDF Library**.
2.  Click **+ Add PDF** and select your file to add it to the list.
3.  Repeat until all reference documents are added.

#Part 2: Add Timeline Reference to Evidence PDF Library.#

1.  Open **Manage Service Timeline**.
2.  Add the service event first, if it does not already exist.
3.  In **Timeline Evidence Files**, select **+ File Reference**.
4.  In **Select Evidence PDF**, select the reference PDF from the drop
    down list.
5.  In the **What does this document prove?** field, enter a short, 
    description of what the reference file is proving (i.e. Proves I 
	was at each of my listed duty stations.)
6.  In the event dropdown, select the specific event the file supports.
    Use **General** only if it is a file used in many referenced events
	(i.e. your NSIPS History of Assignments or PERSTEMPO report).  This
	is so that it will only print out once in the final timeline print
	out.
7.  Enter the page numbers applicable to this proof.  *Note* this is required.
8.  Enter any Optional notes which may help a reviewer identify this proof.  
    This is where you can reference URLs for websites. 
9.  Select **Save Timeline**.

The associated proof-file link appears on that event's card in the
Evidence Timeline view. The event edit list also displays an asterisk at
the left of an event row when a proof file is associated with it.

Examples of useful timeline proof files:

-   Orders supporting a duty-station period.
-   A command history or evaluation supporting an assignment.
-   Sea-service documentation supporting a shipboard period.
-   A qualification or watch-standing record supporting a collateral
    duty.
-   A medical record supporting a dated in-service treatment event.

**Important:** The event dropdown associates a file with a particular
event record. If a file is merely left as **General**, it is not
displayed as proof for a specific event card.

------------------------------------------------------------------------

## 5. Creating and documenting VA issues

Create a separate issue record for each condition or issue you want to
track. Keeping separate records makes it easier to connect the right
symptoms, treatment, dates, and supporting documents to the correct
issue.

Select **+ New Issue**. The editor is divided into five sections,
followed by the Evidence Checklist, Local Evidence Files, and Official
VA References.

### Section 1 --- Summary of the injury/issue details and prove that it happened

  -----------------------------------------------------------------------------------------------
                      Field ID Field                 What to enter
  ---------------------------- --------------------- --------------------------------------------
                         **1** Body location         Select the affected body region.

                         **2** Issue category        Select the broad category that best
                                                     describes the issue.

                         **3** Issue / condition     Give the issue a clear, specific name, such
                               name                  as
                                                     `Left ankle arthritis and loss of motion`.

                         **4** Laterality / side     Enter left, right, bilateral, or another
                                                     useful description.

                         **5** Date of injury /      Enter the date the injury occurred or
                               onset                 symptoms first began. This date drives the
                                                     timeline cross-reference in Field 18's
                                                     section.

                         **6** Current diagnosis (if Enter the current diagnosis when known. If
                               known)                it has not been diagnosed, do not invent
                                                     one.

                         **7** What happened in      Describe the injury, event, illness,
                               service?              exposure, or circumstances. Include where
                                                     and when it happened, who was involved, and
                                                     what you remember.

                         **8** Onset and progression Explain when symptoms began, whether onset
                                                     was sudden or gradual, and how the issue
                                                     changed over time.
  -----------------------------------------------------------------------------------------------

**Good practice:** Separate what you personally remember from what a
record documents. If the exact date is unknown, say so in the narrative
and use the best-supported date in the date field only when appropriate.

### Section 2 --- What was the functional impact of the injury/issue?

  ------------------------------------------------------------------------
                      Field ID Field                 What to enter
  ---------------------------- --------------------- ---------------------
                         **9** Current symptoms and  Describe symptoms,
                               functional impact     frequency, severity,
                                                     triggers, and
                                                     limitations in
                                                     ordinary activities.

                    **10--17** Impact Assessment     Rate pain,
                                                     functionality, work
                                                     performance, and
                                                     quality of life on a
                                                     0--10 scale for a
                                                     typical good day and
                                                     bad day.
  ------------------------------------------------------------------------

The sliders are grouped as follows:

  Field IDs    Measure
  ------------ -----------------------------------------
  **10--11**   Pain --- Good Day / Bad Day
  **12--13**   Functionality --- Good Day / Bad Day
  **14--15**   Work Performance --- Good Day / Bad Day
  **16--17**   Quality of Life --- Good Day / Bad Day

Use the scale consistently. A higher number represents greater pain or
limitation. The purpose is to describe your experience, not to predict a
VA percentage. Use the text in Field 9 to explain what a number looks
like in real life.

For example, instead of writing only `Bad day = 8`, explain whether the
bad day means difficulty standing, needing help with a task, missing
work, stopping an activity, or being unable to complete a normal
routine.

### Section 3 --- Did being in the service cause or worsen this injury/issue?

  ------------------------------------------------------------------------
                      Field ID Field                 What to enter
  ---------------------------- --------------------- ---------------------
                        **18** Relevant service      Identify the service
                               period                period, deployment,
                                                     ship, command, duty
                                                     station, or
                                                     assignment relevant
                                                     to the issue.

                        **19** Claim theory          Select the theory
                                                     that appears
                                                     relevant: direct,
                                                     aggravation of a
                                                     pre-service
                                                     condition, secondary,
                                                     presumptive, or
                                                     other/needs review.

                        **28** Condition this issue  When Field 19 is set
                               is secondary to        to **Secondary service
                                                     connection**, select
                                                     the existing issue
                                                     that represents the
                                                     service-connected
                                                     condition alleged to
                                                     have caused or
                                                     aggravated this one.
                                                     This field is disabled
                                                     for other claim
                                                     theories.

                        **20** Nexus / medical       Record relevant
                               opinion notes         medical opinions or
                                                     clinician statements
                                                     about the
                                                     relationship between
                                                     service and the
                                                     condition.

                        **21** Presumptive basis /   If applicable, record
                               exposure notes        the possible
                                                     presumption or
                                                     exposure and the
                                                     facts that may
                                                     qualify.
  ------------------------------------------------------------------------

#### Field 5 and the timeline cross-reference in Section 3

After you enter a date in **Field 5**, the editor displays timeline
events that were active on that date. An event is included when the
Field 5 date falls on or between that event's start and end dates. If no
matching events are recorded, the application says so.

Use this list as a research prompt. It can help you identify which ship,
duty station, hazardous-duty period, rate, collateral duty, or medical
event may be relevant to the onset date.

It does not automatically prove that an event caused the condition.
Review the underlying records and explain the actual relationship in
Fields 7, 8, 18, 20, and 21 as appropriate.

### Section 4 --- What follow up care and medication have you had due to this injury/issue?

  ------------------------------------------------------------------------
                      Field ID Field                 What to enter
  ---------------------------- --------------------- ---------------------
                        **22** Treatment during      Record sick call,
                               service               clinic visits,
                                                     hospital care,
                                                     profiles, procedures,
                                                     or other in-service
                                                     treatment.

                        **23** Follow-up care and    Record post-service
                               continuity after      appointments,
                               service               referrals, therapy,
                                                     procedures, ongoing
                                                     treatment, and
                                                     recurring symptoms.

                        **24** Medications and       List medication
                               treatment related to  names, approximate
                               this issue            dates, dosage if
                                                     known, whether they
                                                     helped, and any side
                                                     effects.

                        **25** Doctor's appointment  Check the box if an
                               scheduled?            appointment is
                                                     scheduled.

                        **26** Date of doctor's      Enter the scheduled
                               appointment           appointment date.
  ------------------------------------------------------------------------

Use dates and provider names when known. Distinguish between treatment
you received, treatment recommended, and treatment you are waiting to
receive.

### Section 5 --- Miscellaneous

  ------------------------------------------------------------------------
                      Field ID Field                 What to enter
  ---------------------------- --------------------- ---------------------
                        **27** Additional notes      Add relevant details
                                                     that do not fit
                                                     naturally into the
                                                     earlier fields.
  ------------------------------------------------------------------------

#### How Field 28 works with Field 19

Field 28 is located in Section 3, immediately after Field 19. It is used
to identify the parent, service-connected condition for an issue claimed
as secondary. It is not a general-purpose related-issue field.

1.  First set **Field 19** to **Secondary service connection**.
2.  Field 28 becomes available. Select the issue record representing the
    condition that VA has already recognized as service-connected and
    that you believe caused or aggravated the condition being documented.
3.  If Field 19 is set to any other claim theory, Field 28 is disabled.
4.  If the issue is not being claimed as secondary to an already
    service-connected condition, leave Field 19 set to the appropriate
    other theory and do not use Field 28.

A secondary condition does not have to have begun during military
service. Under the secondary-service-connection framework, a separate
condition may qualify when an established service-connected disability
*caused* it or *aggravated* it. The application records the relationship you
identify; it does not determine whether VA will grant service connection
or whether the evidence is sufficient.

**Important:** Do not select a parent issue merely because the two
conditions are related, affect the same body area, or occurred around
the same time. The parent should be the condition already recognized as
service-connected and alleged to be the cause or aggravating factor. If
that status or relationship is uncertain, document the facts and review
the claim theory with an accredited representative before treating it as
a secondary claim.

**Important 2:** Consider all issues primary until it is proven as a secondary
condition to another issue.  You can, for the purposes of organization link them
but just because they are linked in the application, does not mean they are 
linked by the VA.

#### How secondary issues appear in the issue list and printout

When Field 19 is set to **Secondary service connection** and Field 28
identifies a parent issue, the left-hand issue list displays the
secondary issue immediately beneath its selected parent. The **Export
Issue List** printout uses the same grouping. Issues without a selected
parent remain top-level entries.

In the **Evidence Timeline**, secondary issues do not appear as separate
dated entries. Instead, the primary/root issue's timeline card lists all
secondary conditions associated with it at the bottom, including nested
secondary conditions. Select a condition in that list to open that
specific issue record. Clicking the primary issue card itself opens the
primary issue record. The secondary-condition links remain available
regardless of whether the secondary issue has its own injury/onset date.

This grouping is an organizational aid. It reflects the relationship
entered in Field 28; it is not a VA determination that the parent is
service-connected or that the secondary relationship has been proven.

------------------------------------------------------------------------

## 6. Understanding the Evidence Checklist

Each issue's fields are broken into sections described earlier.  These
sections are logically linked for similar fields of each issue.
Each section has a mark to the top right of it.  It is either a red X or
a green checkmark.  As you associate supporting evidence to each section,
the mark will change from an X to a checkmark.  The color coding on the
left side list is dependent only on how many sections of an issue have 
supporting evidence.

0 sections with supporting evidence = red
1-2 sections with supporting evidence = Yellow
3-5 sections with supporting evidence = Green

As with every previous indication, this is not a guarantee of a supported
claim, it is merely a representation of how much evidence you have applied. 

------------------------------------------------------------------------

## 7. Attaching proof files to issue fields

Issue evidence is managed in the exact same manner as the evidence for the
timeline events.

### 7.1 Removed Section

- removed section from previous version of guide.                    


### 7.2 Example issue-file associations

  -----------------------------------------------------------------------
  Document                            Suggested field association
  ----------------------------------- -----------------------------------
  Current diagnostic report           Field 6 --- Current diagnosis

  Service treatment record describing Field 7 --- What happened in
  the injury                          service?

  Statement describing when symptoms  Field 8 --- Onset and progression
  began                               

  Medical opinion connecting the      Field 20 --- Nexus / medical
  condition to service                opinion notes

  Post-service treatment record       Field 23 --- Follow-up care and
                                      continuity

  Medication history                  Field 24 --- Medications and
                                      treatment

  Lay statement describing            Field 9 --- Current symptoms and
  limitations                         functional impact, or the relevant
                                      evidence prompt
  -----------------------------------------------------------------------

A document can support more than one point. If the application does not
provide multiple assignments for a single file entry, you can add
another link entry pointing to the same document and assign it to
another field. Use the notes to explain the distinct point each
association supports.  If more than one of the same reference and page is used
in an issue, it is recommended to select -- General / unassigned -- as the 
assignment drop down to save print space.

### 7.3 File paths and browser limitations

The optional notes may be used to supply links to files either locally or online.

For example, a local link may look like:

``` text
file:///C:/Users/YourName/Documents/VA-Evidence/2022-11-04_Orthopedic-Consult.pdf
```

A web-based document link may look like:

``` text
https://example.org/records/document.pdf
```

Use the correct path format for your computer. A path that works on one
computer may not work on another. Moving or renaming the original
document can break the link. Some browsers restrict local-file links
depending on how the page is opened and the browser's security settings.

**Do not assume that a file is backed up because its link appears in the
application.** The JSON export stores the reference, label, assignment,
and notes---not the underlying PDF, image, or document. 

Use the Backup (ZIP + PDFs) regularly to save all related data.

### 7.4 Timeline proof files versus issue proof files

These are two separate attachment systems:

-   **Timeline proof files** are added under **Manage Service Timeline →
    Timeline Evidence Files** and associated with a specific service
    event.
-   **Issue proof files** are added under **Local Evidence Files** in an
    individual issue record and assigned to an issue field.

A duty-station order might belong to a timeline event. A medical report
about a particular condition might belong to that issue's Field 6 or
Field 23. A document can be referenced in both places when it supports
both a service event and an issue.

------------------------------------------------------------------------

## 8. Using the Navy rate, job-code, and collateral-duty list

When you add a timeline event and choose **MOS/COLLATORAL/Rate**, the
editor provides a dropdown populated from the JavaScript array named:

``` javascript
const NAVY_JOB_CODES = [
```

This array is in the application's `<script>` section. In the current
version, it begins around line 640 and ends around line 766. Line
numbers can change as the application is updated; search the source for
`const NAVY_JOB_CODES`.

Each entry is a JavaScript object. The common properties are:

-   `code`: the code, rate, rating, watch, qualification, or
    collateral-duty label shown in the dropdown.
-   `nomenclature`: the human-readable title.
-   `description`: a description of the work or duty.
-   `hazards`: an optional description of potential occupational
    hazards.
-   `status`: an optional note such as current, legacy, or included for
    historical continuity.

### 8.1 Add a new entry

1.  Make a backup copy of the HTML application before editing it.
2.  Open the HTML file in a code editor such as Visual Studio Code or
    Notepad++.
3.  Search for `const NAVY_JOB_CODES = [`.
4.  Find the end of the array, immediately before its closing `];`.
5.  Add a comma after the previous object if it does not already have
    one.
6.  Add a new object using the same property names and syntax.
7.  Save the HTML file.
8.  Open the updated HTML file in the browser and test the new dropdown
    entry by creating a MOS/COLLATORAL/Rate event.

Example:

``` javascript
{
    code: "IT - Network Operations",
    nomenclature: "Information Systems Technician — Network Operations",
    status: "Example entry — verify applicable period",
    description: "Operates, maintains, and troubleshoots network infrastructure, servers, communications services, and user systems in shore or afloat environments.",
    hazards: "Potential ergonomic strain from prolonged computer work; electrical and lifting hazards during equipment installation; fatigue or stress during operational support."
},
```

This is an example of the array format, not an official Navy rating
description. Verify the correct code, title, historical period, duties,
and exposures before using an entry in a personal record.

### 8.2 Important syntax rules

-   Every property name must be followed by a colon.
-   Text values must be enclosed in quotation marks.
-   Separate properties with commas.
-   Separate objects with commas.
-   Do not put a comma after the final object in the array if the
    surrounding JavaScript syntax does not allow it.
-   Do not delete the array's opening `[` or closing `];`.
-   Avoid duplicate `code` values because the code is used to find the
    selected entry.

### 8.3 What happens when a code is selected

When a code is selected for a MOS/COLLATORAL/Rate event, the application
copies the selected entry's `code`, `nomenclature`, and `description`
into that event. The timeline can then display the code and description
with the event.

The current interface does not provide a separate editor for the
`NAVY_JOB_CODES` array; changing the list requires editing the HTML
source. The `hazards` property exists in some array entries, but the
current event-selection handler does not copy it into the timeline event
or display it as a separate hazard report. Adding a `hazards` value to
an entry alone therefore does not create a visible hazard assessment.

### 8.4 Other useful arrays to customize

The application also contains these constants:

  ----------------------------------------------------------------------------
  Array                   What it controls        Search for
  ----------------------- ----------------------- ----------------------------
  Body locations          Choices in Field 1      `const BODY_LOCATIONS = [`

  Issue categories        Choices in Field 2      `const ISSUE_TYPES = [`

  Claim theories          Choices in Field 19     `const CLAIM_PATHS = [`

  Timeline event types    Choices for service     `const EVENT_TYPES = [`
                          timeline events         

  Navy codes and duties   MOS/COLLATORAL/Rate     `const NAVY_JOB_CODES = [`
                          dropdown                
  ----------------------------------------------------------------------------

When adding a new timeline event type, adding it to `EVENT_TYPES` makes
it available in the event-type dropdown. The timeline color mapping is
handled separately in `timelineColor(type)`. If you want a new event
type to have its own color, add a matching mapping there as well.

Changing array entries affects the choices available in the application
code. It does not automatically update existing issue or event records
already saved in local storage.

------------------------------------------------------------------------

## 9. Toxic Exposure Register

The toxic exposure register is used as a way to store exposure to toxic 
materials throughout your career in a singular place.  For supporting 
evidence to Toxic Exposures, please use the timeline file references.


------------------------------------------------------------------------

## 10. Printing and exporting

### 10.1 Export Timeline

Select **Export Timeline** to open the browser print dialog with the
master timeline. Use the browser's print destination to print a paper
copy or save it as a PDF.

### 10.2 Export Issue List

Select **Export Issue List** to print the VA SHA followed by a concise
summary of all issues.
The summary includes basic identifying and chronology details such as
category, location, laterality, onset date, claim theory, diagnosis,
symptoms/impact, and the service event description.

### 10.3 Export Selected Issue

1.  Open **Issue Tracker / Evidence**.
2.  Select the issue you want to print.
3.  Select **Export Selected Issue**.
4.  Review the print preview.
5.  Print or save as PDF.

The selected issue export is a display copy, not an editable form. Text
inputs and dropdowns are converted to static text, checkboxes are shown
as Yes/No, and the impact sliders remain visible with their selected
values. The export removes editing buttons.

### 9.4 Export JSON --- your working backup

Use **Export JSON** to download a data backup. It includes the issue
records and the service timeline data.

A recommended routine:

-   Export JSON after a substantial data-entry session.
-   Export JSON before editing the HTML source or changing arrays.
-   Keep multiple dated backups rather than overwriting your only
    backup.
-   Store a copy somewhere separate from the computer running the
    application.

### 9.5 Import JSON

Use **Import JSON** to restore a previously exported backup. The import
expects a JSON file containing an `issues` array. When the exported file
includes timeline data, that timeline is restored as well.

Importing replaces the currently loaded issue and timeline data. Export
the current data first if you might need to return to it.

------------------------------------------------------------------------

## 10. A recommended workflow for building a complete record

The following order helps keep the work manageable.

### Step 1 --- Establish the service chronology

-   Enter service entry and exit dates.
-   Add duty stations, ships, sea-service periods, hazardous-duty
    periods, medical events, and relevant rates or collateral duties.
-   Use dates from records where possible.
-   Attach orders, personnel records, and other proof files to the
    events they support.

### Step 2 --- Create one issue record per condition

-   Give each issue a specific name.
-   Select the body location and issue category.
-   Enter the onset date if known.
-   Describe the event and symptom progression.
-   Avoid combining unrelated conditions into one record merely because
    they affect the same body region.

### Step 3 --- Document functional impact

-   Describe symptoms in Field 9.
-   Complete the good-day and bad-day sliders.
-   Explain the real-world meaning of the ratings with examples.

### Step 4 --- Connect the issue to service

-   Enter the relevant service period.
-   Review the timeline events displayed for the Field 5 date.
-   Select the claim theory that appears applicable, or mark it for
    review with an accredited representative.
-   If Field 19 is **Secondary service connection**, use Field 28 to
    select the already service-connected parent condition alleged to
    have caused or aggravated this issue. Otherwise, Field 28 remains
    disabled and is not used.
-   Record medical opinion or exposure information where relevant.
-   Link records to the fields they support.

### Step 5 --- Document treatment and continuity

-   Enter treatment received during service.
-   Add post-service treatment, appointments, referrals, and procedures.
-   Record medication history and response.
-   Update appointment details when scheduled.

### Step 6 --- Review the Evidence Checklist

-   Follow each incomplete checklist item to its referenced field ID.
-   Make sure the field contains a useful description.
-   Add a supporting evidence link where available.
-   Use notes to identify relevant pages or facts in longer documents.

### Step 7 --- Export and review

-   Export the timeline.
-   Export the issue list.
-   Export individual issue records for review.
-   Export a JSON backup.
-   Check that the linked evidence files still open.

------------------------------------------------------------------------

## 11. Data safety, privacy, and troubleshooting

### 11.1 Where the data is stored

The application is designed to run locally in your browser. It uses
browser local storage for issue and timeline data. The issue data and
timeline data are stored under separate local-storage keys and are
bundled together when you use **Export JSON**.

The data is associated with the browser and local browser profile used
to open the application. It is not automatically synchronized to another
computer or browser.

### 11.2 Protect your records

-   Export JSON backups regularly.
-   Back up the actual evidence folder separately.
-   Do not rely on browser local storage as the only copy.
-   Do not clear browser site data or local storage unless you have a
    current backup.
-   Be cautious when using shared computers or shared browser profiles.
-   Treat medical, personnel, and VA-related documents as sensitive
    personal information.

### 11.3 If a proof-file link does not open

Check the following:

1.  Does the original file still exist?
2.  Has the file or its parent folder been renamed or moved?
3.  Is the path correct for this computer?
4.  Does the link begin with the correct `file:///` format for a local
    file?
5.  If it is a web URL, is it a valid `https://` or `http://` address?
6.  Is the browser blocking access to local files?

A JSON backup preserves the link text but cannot restore a file that was
moved, deleted, or never backed up.

### 11.4 If the timeline is missing

-   Confirm that you imported the correct JSON backup.
-   Use a backup exported by this integrated application.
-   Check whether the backup includes timeline data.
-   Remember that the issue list and service timeline are both included
    in the application's Export JSON output.

### 11.5 If a new rate or category does not appear

-   Confirm that you edited the correct array.
-   Check commas, quotation marks, braces, and the closing `];`.
-   Save the HTML file.
-   Close and reopen or refresh the updated HTML file.
-   For a rate/job-code entry, confirm the event type is
    **MOS/COLLATORAL/Rate**.
-   For a new timeline event type, confirm the value was added to
    `EVENT_TYPES`.

If the page becomes blank after a code edit, restore the previous HTML
backup and check the browser developer console for a JavaScript syntax
error.

------------------------------------------------------------------------

## 12. Evidence organization principles

The application is most useful when the record is specific,
chronological, and traceable to source material.

-   **Be factual:** distinguish personal recollection, a medical
    opinion, and an official record.
-   **Be chronological:** use dates and explain uncertainty.
-   **Be specific:** identify the ship, command, duty station, event,
    treatment, or activity when known.
-   **Connect evidence to a purpose:** explain what each document
    supports rather than attaching files without context.
-   **Record both good and bad days:** describe the range of functional
    impact accurately.
-   **Do not overstate:** a duty code or hazard description is a
    research lead, not proof that a particular exposure occurred.
-   **Preserve original records:** keep source documents unchanged and
    maintain separate backups.
-   **Review with a qualified representative:** use the application to
    organize facts and records, not to make the final legal or medical
    determination.

------------------------------------------------------------------------

## 13. Quick-reference checklist

### Initial setup

-   [ ] Create a stable evidence folder.
-   [ ] Enter service entry and exit dates.
-   [ ] Add major duty stations, ships, sea-service, and hazardous-duty
    periods.
-   [ ] Attach proof files to the appropriate timeline events.
-   [ ] Export a JSON backup.

### For each issue

-   [ ] Create a separate issue record.
-   [ ] Complete Fields 1--8.
-   [ ] Complete Field 9 and sliders 10--17.
-   Complete Fields 18--21 and, when Field 19 is Secondary service
    connection, identify the parent condition in Field 28.
-   Complete Fields 22--26.
-   Review Field 27 and confirm the Field 28 relationship, if used.
-   [ ] Add evidence-file links and assign them to the appropriate
    fields.
-   [ ] Review the Evidence Checklist.
-   [ ] Export the selected issue for review.

### Ongoing maintenance

-   [ ] Add new service or medical events as records become available.
-   [ ] Update treatment, medication, and appointment information.
-   [ ] Verify proof-file links after moving folders or changing
    computers.
-   [ ] Export JSON backups regularly.
-   [ ] Back up the actual evidence documents separately.

------------------------------------------------------------------------

*This manual describes the application interface and code structure in
the integrated Evidence Timeline HTML file inspected for this guide,
including the Field 19 / Field 28 secondary-condition relationship and
issue-list grouping. Interface details and source-code line numbers may
change in later versions. Always verify current VA requirements and seek
assistance from an accredited representative for claim-specific advice.*


-------------------------------------------------------------------------
-------------------------------------------------------------------------
-------------------------------------------------------------------------
-------------------------------------------------------------------------
-------------------------------------------------------------------------
-------------------------------------------------------------------------
-------------------------------------------------------------------------
-------------------------------------------------------------------------


# Risk Analysis Report: VA-Service-Tracker.html

## Development Credits
**Original Code Generation:** Created using the QWEN3.8 model.
**Additional Scripting:** Enhanced by ChatGPT 4.
**Manual Refinement:** Edited and debugged by Thomas Lothridge to fix bugs and implement additional functionality.
**Security Analysis:** Conducted by Gemma-4-12b-heritic-abliterated Locally Uncensored model.

---

## Executive Summary
The file `VA-Service-Tracker.html` was analyzed for security threats, backdoors, AI signatures, and exploitable vulnerabilities. The application is a client-side "Local-only" tool designed to manage VA service connection evidence. Because the application does not communicate with any external servers (no network requests), the risk profile is significantly lower than that of a web-based application.

---

## Malware and Backdoor Analysis
**Status: No Malicious Activity Detected.**

*   **Network Requests:** The script contains no `fetch`, `XMLHttpRequest`, or external API calls. Data remains within the user's browser environment.
*   **Obfuscation:** There is no evidence of packed, encrypted, or intentionally obfuscated code designed to hide malicious payloads.
*   **Backdoors:** No unauthorized remote access points or "phone-home" mechanisms were identified.

---

## AI Signatures
**Status: High Confidence AI Influence.**

The codebase exhibits several hallmarks of LLM-assisted development:
1.  **Modular Structure:** The use of extensive, well-documented constants (e.g., `NAVY_JOB_CODES`, `FIELD_GUIDANCE`) is typical of AI-generated architectural scaffolding.
2.  **Template Literals:** The UI logic relies heavily on template literals to inject HTML into the DOM, a common pattern suggested by modern LLMs for single-file applications.
3.  **Defensive Programming:** The inclusion of specific sanitization functions (`esc()` and `attr()`) mirrors standard AI recommendations for preventing basic XSS in data-entry forms.

---

## Vulnerability Assessment

### 1. Local Storage Data Exposure
*   **Description:** The tool uses `localStorage` to persist user data. While this protects against remote server-side attacks, any other script running on the same origin (domain) can read this data.
*   **Risk Level:** Low/Medium.

### 2. Cross-Site Scripting (XSS) Risk
*   **Description:** The application uses manual sanitization to handle user input. While it covers basic characters, complex or nested payloads could potentially bypass the `esc()` function if a malicious JSON file is imported.
*   **Risk Level:** Low.

---

## Exploitability Matrix

### AI Agent Exploitation
*   **Likelihood:** Very Low.
*   **Description:** An AI agent would require direct access to your local browser session or operating system permissions to extract data from the `localStorage` of a local file. Without such access, it cannot interact with the tracker.

### Script Kiddy Exploitation
*   **Likelihood:** Low/Medium.
*   **Description:** A script kiddy could attempt social engineering by providing you with a "malicious" JSON import file. If that file contains an XSS payload that bypasses the internal sanitization, it could execute code in your browser context.

### Professional Hacker Exploitation
*   **Likelihood:** Low.
*   **Description:** Because there is no backend server to breach, a professional hacker would have to rely on local machine compromise (malware/keyloggers) or highly sophisticated side-channel attacks to access the data stored in your browser's local storage.
