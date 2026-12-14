# Project 01: Help Desk Ticketing & Troubleshooting

## 1. Project Overview

This project combines an initial Windows 11 performance investigation with a simulated Jira Service Management ticketing workflow. Both phases are documented below.

**Overall project status: COMPLETE — 2 of 2 phases documented.**

The objective was to investigate a reported computer performance issue, examine Windows system resources, collect relevant information, document findings, and determine appropriate next steps.

- **Role:** IT Support Technician
- **Company:** ABC Solutions (simulated environment)
- **Ticket Number:** #001
- **Operating System:** Windows 11
- **Tools Used:** Windows Task Manager and Windows Settings

## 2. Help Desk Ticket

**Ticket #001 — Computer Running Slowly**

**Employee report:**

> Good morning, my computer has been really slow today. It takes forever to open applications and sometimes everything freezes. Can someone help?

**Reported symptoms:**
- Slow application launch times.
- General computer sluggishness.
- Occasional system freezing.

The symptoms could have several possible causes, including high memory utilization, excessive background processes, limited storage, or other system-related issues. The purpose of the investigation was to collect evidence before recommending changes.

## 3. Investigation Objectives

The investigation focused on:

1. Reviewing overall system resource utilization.
2. Identifying processes consuming the most memory.
3. Examining installed RAM and current memory usage.
4. Reviewing disk activity.
5. Identifying enabled startup applications.
6. Checking available storage space.
7. Documenting findings and determining recommended next steps.

## 4. Environment and Tools

| Category | Details |
|---|---|
| Operating System | Windows 11 |
| Investigation Tool | Task Manager |
| Additional Tool | Windows Settings |
| Resource Metrics | CPU, Memory, Disk, Network |
| Storage Review | Settings → System → Storage |
| Environment | Personal Windows laptop used for a simulated support exercise |

**Environment clarification:** ABC Solutions and employee Ticket #001 are fictional. My personal Windows laptop was used as the practice environment. These findings are not represented as verified measurements from an actual ABC Solutions employee's computer.

## 5. Troubleshooting Procedure

Each step below follows the same format: the tool used, the procedure performed, a screenshot of the actual interface, the observations recorded, the finding, and the purpose of the check.

### Step 1: Review Overall System Performance

**Tool:** Task Manager → Processes

**Procedure:**

1. Open Task Manager by pressing `Ctrl + Shift + Esc`.
2. Select the **Processes** tab.
3. Review the overall utilization of CPU, Memory, Disk, and Network.
4. Record the resource utilization displayed during the initial assessment.

**Screenshot — Initial Task Manager Assessment**

![Screenshot 1: Initial Task Manager resource utilization](screenshots/IMG_1767.jpeg)

**Initial observations:**
- CPU utilization was approximately 9–10% during the initial reading, with later readings around 10–20%.
- Memory utilization initially appeared around 85–92%.
- Disk activity was approximately 0%.
- Network activity was approximately 0%.

**Finding:**

Memory utilization appeared relatively high compared with the other resource readings and warranted further investigation. CPU utilization was moderate, while disk and network activity were low at the time of observation.

**Purpose:**

Establish a baseline of system resource utilization and identify which areas may require closer examination.

### Step 2: Identify Processes Using the Most Memory

**Tool:** Task Manager → Processes

**Procedure:**

1. Remain on the **Processes** tab in Task Manager.
2. Locate the **Memory** column.
3. Select the Memory column heading to sort processes by memory usage.
4. Review the applications and processes consuming the most RAM.
5. Record the highest memory consumers observed.

**Screenshot — Processes Sorted by Memory Usage**

![Screenshot 2: Processes sorted by memory usage](screenshots/IMG_1768.jpeg)

**Highest reported memory consumers:**

| Process | Memory Usage |
|---|---:|
| Microsoft Edge | 1,537 MB |
| Phone Link | 106.6 MB |
| Microsoft Defender Antimalware Service | 98 MB |

**Finding:**

Microsoft Edge was the largest memory consumer among the processes identified during this review. Its memory usage was substantially higher than the other listed processes.

This observation identifies an area for further review; it does not, by itself, prove that the application is malfunctioning or is the root cause of the reported symptoms.

**Purpose:**

Identify applications consuming significant system memory and determine which processes may be contributing to overall memory utilization.

### Step 3: Examine Installed Memory

**Tool:** Task Manager → Performance → Memory

**Procedure:**

1. In Task Manager, select the **Performance** tab.
2. Select **Memory** from the performance options.
3. Review the installed memory and the amount currently in use.
4. Record the installed RAM and the reported memory usage.

**Screenshot — Task Manager Performance: Memory**

![Screenshot 3: Task Manager memory performance](screenshots/IMG_1769.jpeg)

**Observations:**
- Installed RAM: 8 GB.
- Reported memory in use: approximately 7.8 GB.

**Finding:**

The system had approximately 7.8 GB of its 8 GB of installed RAM in use during this observation. This suggested very limited available memory at that moment.

High memory utilization can contribute to sluggish application performance, especially when multiple applications are running simultaneously.

**Purpose:**

Determine whether the computer has limited available RAM and whether memory pressure may be contributing to the performance symptoms.

**Measurement note:** The initial Processes reading showed approximately 85–92% memory utilization, while the later Performance review reported approximately 7.8 GB in use. These readings were taken at different points during the investigation and should not be treated as an identical measurement.

### Step 4: Review Disk Activity

**Tool:** Task Manager → Performance → Disk 0 (C:)

**Procedure:**

1. In Task Manager, remain on the **Performance** tab.
2. Select **Disk 0 (C:)**.
3. Review the disk performance information.
4. Locate the active-time reading and record the activity observed.

**Screenshot — Task Manager Performance: Disk**

![Screenshot 4: Task Manager disk performance](screenshots/IMG_1770.jpeg)

**Observations:**
- Disk active time fluctuated between approximately 0% and 1% during the observation.

**Finding:**

Disk activity was low at the time of the review. This describes the activity observed during that check; it does not establish that the drive is healthy or rule out storage-related performance problems.

**Purpose:**

Check whether disk activity appears unusually high during the investigation and gather another data point when evaluating possible causes of slow performance.

### Step 5: Review Startup Applications

**Tool:** Task Manager → Startup apps

**Procedure:**

1. Open or return to Task Manager.
2. Select **Startup apps**.
3. Review the applications listed.
4. Identify which applications are enabled and which are disabled.
5. Review the displayed startup-impact ratings.
6. Record any applications marked with a High startup impact.

**Screenshot — Startup Applications**

![Screenshot 5: Windows startup applications](screenshots/IMG_1771.jpeg)

**Observations:**
- Approximately 15 startup applications were listed.
- 7 applications were enabled.
- 8 applications were disabled.
- OneDrive displayed a **High** startup impact.
- Other entries displayed impact levels such as Not measured, None, or Medium.

**Finding:**

OneDrive was identified as having a High startup impact. Startup applications can affect startup time and may continue using system resources after sign-in.

No startup applications were disabled or uninstalled during this investigation. Application usage and business requirements would need to be understood before making changes.

**Purpose:**

Identify applications configured to launch automatically and determine whether any startup behavior warrants additional review.

### Step 6: Review Available Storage Space

**Tool:** Windows Settings → System → Storage

**Procedure:**

1. Open Windows **Settings**.
2. Select **System**.
3. Select **Storage**.
4. Review the storage overview.
5. Record the amount of storage used and the amount available.

**Screenshot — Windows Storage Overview**

![Screenshot 6: Windows storage overview](screenshots/IMG_1772.jpeg)

**Observations:**
- Used storage: 45.9 GB.
- Available storage: 11.3 GB.

**Finding:**

The device had approximately 11.3 GB of available storage compared with 45.9 GB of used storage. Available storage was worth reviewing as part of the overall investigation.

The storage overview alone does not establish that limited storage caused the reported symptoms. No files or applications were deleted during this exercise.

**Purpose:**

Check available storage capacity and identify whether storage usage may require further investigation before recommending cleanup or other changes.

## 6. Consolidated Investigation Findings

| Area Investigated | Observation | Assessment |
|---|---|---|
| CPU | Approximately 9–20% | No unusually high CPU usage observed during the checks |
| Memory | 8 GB installed; approximately 7.8 GB reported in use | Potential memory pressure |
| Processes | Edge used approximately 1,537 MB | Largest identified memory consumer |
| Disk Activity | Approximately 0–1% active time | Low activity during observation |
| Startup Apps | 7 enabled; OneDrive had High impact | Further review may be useful |
| Storage | 45.9 GB used; 11.3 GB free | Available storage warrants review |

*Resource measurements were collected at different points during the investigation. Utilization can change over time.*

## 7. Analysis

The investigation identified two areas that warrant additional attention:

**1. Memory utilization**

The system had 8 GB of installed RAM, with approximately 7.8 GB reported in use during the Performance review. Microsoft Edge was the largest memory consumer among the processes identified.

High memory utilization can contribute to sluggish application performance, particularly when multiple applications are running simultaneously. Additional testing would be needed to determine whether memory pressure was responsible for the reported symptoms.

**2. Available storage**

The storage review showed approximately 11.3 GB of available space. Limited available storage can affect system maintenance, updates, and application operations. However, the investigation did not establish that storage limitations caused the reported symptoms.

Other observations, including low disk activity during the review and moderate CPU utilization, did not independently identify a root cause.

## 8. Recommended Next Steps

The following actions are recommended before determining a final diagnosis:

1. Confirm whether the employee continues to experience slow performance.
2. Review memory usage while reproducing the reported symptoms.
3. Examine background processes and applications consuming memory.
4. Investigate which files and applications are using available storage.
5. Review OneDrive configuration and determine whether it is necessary before changing its startup behavior.
6. Check Windows Update status and available system updates.
7. Run appropriate system diagnostics if the symptoms persist.
8. Escalate to a higher-level technician if the issue remains unresolved after initial troubleshooting.

Any changes should be approved and documented before implementation.

## 9. Ticket Status and Outcome

**Status: OPEN — Pending Further Investigation**

The initial troubleshooting investigation was completed. However:

- A confirmed root cause was not established.
- No corrective changes were implemented.
- The reported performance issue was not verified as resolved.
- Additional investigation is required before recommending a permanent solution.

**Outcome:** Initial system performance assessment completed. Findings documented, potential areas of concern identified, and additional troubleshooting steps recommended.

The ticket should remain open until the underlying issue is diagnosed and an appropriate resolution is verified.

## 10. What I Learned

Through this exercise, I practiced:

- Navigating Windows Task Manager.
- Understanding CPU, memory, disk, and network utilization.
- Identifying processes consuming system memory.
- Reviewing installed RAM and memory usage.
- Examining startup applications.
- Checking available storage through Windows Settings.
- Collecting and documenting technical evidence.
- Distinguishing between an observation, a potential cause, and a confirmed diagnosis.
- Recognizing when further troubleshooting or escalation is necessary.

Most importantly, I learned that effective IT support involves following a systematic troubleshooting process rather than immediately assuming what is wrong or making changes without evidence.

## 11. Evidence and Screenshots

All six screenshots are embedded in the corresponding troubleshooting steps above. The original image files are also stored in the `screenshots/` directory within this project.

## 12. Conclusion

This project demonstrates a foundational help desk troubleshooting workflow using Windows 11.

Although the investigation did not produce a confirmed resolution, it established a baseline, identified areas requiring additional attention, and documented the next steps.

A successful IT support investigation does not require guessing at a solution. It requires gathering accurate information, analyzing the evidence, documenting findings, and knowing when to continue troubleshooting or escalate an issue.

**Phase 1 completed:** Initial investigation and documentation. The overall Lab 01 project includes the separate Phase 2 Jira ticketing exercise below.



---

# Phase 2: Help Desk Ticketing and Customer Communication

## 1. Project Overview

This phase demonstrates how an IT support technician manages a reported issue through a service desk platform, from ticket creation to customer communication and workflow completion.

- **Role:** IT Support Technician
- **Organization:** ABC Solutions (fictional practice environment)
- **Service Desk:** ABC Solutions IT Service Desk
- **Platform:** Jira Service Management
- **Ticket:** ABCSD-1 — Slow computer performance
- **Scenario:** An employee reports that their company computer is running slowly, even when no demanding applications are open.

## 2. Help Desk Ticket

**Ticket ABCSD-1 — Slow computer performance**

**Employee report:**

> My computer is running slowly, even with no heavy applications open.

**Objective:**

Manage the reported performance issue using a service desk workflow, document the investigation, communicate with the employee, and record the ticket outcome.

## 3. Environment and Tools

| Category | Details |
|---|---|
| Service management platform | Jira Service Management |
| Service desk | ABC Solutions IT Service Desk |
| Ticket key | ABCSD-1 |
| Ticket type / subject | Slow computer performance |
| Technician role | IT Support Technician |
| Environment | Simulated internal IT support scenario |

**Environment clarification:** ABC Solutions, the employee interaction, and the Jira incident are part of a fictional practice scenario. The Phase 1 Windows 11 investigation was performed separately on a personal laptop. The Jira exercise practices the service desk workflow; it does not represent a real employee support engagement.

## 4. Help Desk Procedure

Each step documents the service desk action, the evidence captured, what the action demonstrates, and why it matters in an IT support environment.

### Step 1: Create and Review the Incident Ticket

**Tool:** Jira Service Management → ABC Solutions IT Service Desk

**Procedure:**

1. Created an incident ticket for the reported slow computer performance.
2. Entered a concise summary describing the issue.
3. Recorded the employee's reported symptoms.
4. Located the ticket in the service desk queue.

**Screenshot — Incident Ticket / Queue**

![Screenshot 1: Jira incident ticket and queue](screenshots/IMG_1774.jpeg)

**Finding:**

The reported issue was captured as ticket **ABCSD-1**, providing a trackable record for the support request.

**Purpose:**

Create a central record of the issue so it can be assigned, investigated, updated, and tracked through the service desk workflow.

### Step 2: Assign the Ticket and Document the Investigation

**Tool:** Jira Service Management → ABCSD-1

**Procedure:**

1. Assigned the ticket to the technician account.
2. Changed the ticket status to **In Progress**.
3. Added internal notes to document the reported symptoms and the investigation context.
4. Recorded that CPU, memory, and disk had been checked during the separate Phase 1 exercise.
5. Added a note that the issue remained under investigation before practicing the simulated resolution.

**Screenshots — Ticket Notes and Investigation Documentation**

![Screenshot 2: Jira ticket investigation notes](screenshots/IMG_1775.jpeg)

![Screenshot 3: Jira ticket investigation documentation](screenshots/IMG_1776.jpeg)

**Finding:**

The ticket contains internal documentation describing the reported performance concern and the investigation context. Internal notes are intended for the support team; they are distinct from messages sent to the customer.

**Purpose:**

Maintain a clear activity history so another technician can understand what has been reported, what has been reviewed, and what work remains.

### Step 3: Practice the Ticket Status Workflow

**Tool:** Jira Service Management → ABCSD-1

**Procedure:**

1. Reviewed the available ticket workflow actions.
2. Practiced moving the ticket from its active investigation state to **Done**.
3. Used the transition screen to complete the workflow action.

**Screenshot — Ticket Status Changed to Done**

![Screenshot 4: Jira ticket status changed to Done](screenshots/IMG_1777.jpeg)

**Finding:**

The exercise demonstrates how a technician updates a ticket's workflow status after documenting an outcome.

**Purpose:**

Show familiarity with ticket lifecycle management and the importance of keeping ticket status aligned with the documented outcome.

### Step 4: Communicate the Outcome to the Customer

**Tool:** Jira Service Management → Customer reply

**Procedure:**

1. Prepared a customer-facing update in plain language.
2. Explained the illustrative troubleshooting actions used in the practice scenario.
3. Communicated the simulated outcome to the employee.

**Screenshot — Customer-Facing Update**

![Screenshot 5: Customer update in Jira](IMG_1778.jpeg)

**Example customer communication:**

> Your computer was running slowly due to unnecessary background programs. In this practice scenario, the technician closes nonessential programs, reviews startup applications, restarts the computer, and checks whether responsiveness improves. The simulated outcome is improved performance.

**Finding:**

The customer-facing message communicates the issue and the illustrative resolution in language that is easier for a nontechnical user to understand.

**Purpose:**

Practice clear, professional customer communication and distinguish a public reply from internal ticket notes.

## 5. Simulated Resolution and Scope

For this workflow exercise, the illustrative resolution scenario involved reviewing background processes, closing nonessential applications, reviewing unnecessary startup applications, restarting the computer, and checking performance afterward.

**Important limitation:** These corrective actions were not performed on an employee's computer during this Jira exercise. The improved-performance outcome is simulated for workflow practice and is not a verified repair. The actual Windows resource observations and findings belong to the separate Phase 1 investigation documented above. No real customer device repair or employee interaction is claimed.

## 6. Skills Practiced

Through this exercise, I practiced:

- Creating and managing an incident ticket in Jira Service Management.
- Recording a clear issue summary and employee-reported symptoms.
- Assigning ticket ownership.
- Updating a ticket's workflow status.
- Writing internal notes for technician-facing documentation.
- Distinguishing internal notes from customer-facing replies.
- Communicating a technical outcome in plain language.
- Recording a simulated resolution while distinguishing it from verified real-world work.
- Organizing screenshots as evidence of a service desk workflow.

## 7. What I Learned

This phase reinforced that IT support involves more than identifying a technical issue. A technician must also create a useful ticket, maintain an accurate activity history, communicate clearly with the customer, and keep the ticket status consistent with the work performed.

I also practiced the difference between internal documentation, which supports the IT team, and a customer reply, which explains the situation and outcome to the person who reported the issue.

## 8. Conclusion

Phase 2 demonstrates a simulated internal IT help desk workflow using Jira Service Management. The exercise extends the technical investigation from Phase 1 by showing how a reported issue can be documented, assigned, updated, and communicated through a service desk platform.

**Project 01 — Phase 2 completed:** Jira ticketing workflow, internal documentation, customer communication, and simulated status completion.
