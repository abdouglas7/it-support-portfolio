Project 01: Help Desk Troubleshooting — Windows 11 Performance Investigation

1. Project Overview

This project demonstrates a foundational IT support troubleshooting workflow using a simulated help desk ticket.

The objective was to investigate a reported computer performance issue, examine Windows system resources, collect relevant information, document findings, and determine appropriate next steps.

Role: IT Support Technician
Company: ABC Solutions (simulated environment)
Ticket Number: #001
Operating System: Windows 11
Tools Used: Windows Task Manager and Windows Settings

2. Help Desk Ticket

Ticket #001 — Computer Running Slowly

Employee report:

Good morning, my computer has been really slow today. It takes forever to open applications and sometimes everything freezes. Can someone help?

Initial Assessment

The employee reported:

* Slow application launch times.
* General computer sluggishness.
* Occasional system freezing.

The symptoms could have several possible causes, including high memory utilization, excessive background processes, limited storage, or other system-related issues.

The purpose of the investigation was to collect evidence before recommending changes.

3. Investigation Objectives

The investigation focused on:

1. Reviewing overall system resource utilization.
2. Identifying processes consuming the most memory.
3. Examining installed RAM and current memory usage.
4. Reviewing disk activity.
5. Identifying enabled startup applications.
6. Checking available storage space.
7. Documenting findings and determining recommended next steps.

4. Environment and Tools

Category	Details
Operating System	Windows 11
Investigation Tool	Task Manager
Additional Tool	Windows Settings
Resource Metrics	CPU, Memory, Disk, Network
Storage Review	System → Storage
Environment	Personal Windows laptop used for a simulated support exercise

Environment clarification: ABC Solutions and employee Ticket #001 are fictional. The Windows laptop was used as the practice environment; these findings are not represented as verified measurements from an actual ABC Solutions employee’s computer.

5. Troubleshooting Procedure

Step 1: Review Overall System Performance

Tool: Task Manager → Processes

Opened Task Manager using Ctrl + Shift + Esc and reviewed the overall utilization of system resources.

Initial observations:

* CPU utilization fluctuated around 9–10%, with later readings around 10–20%.
* Memory utilization initially appeared around 85–92%.
* Disk activity was approximately 0%.
* Network activity was approximately 0%.

Purpose: Establish a baseline of system resource utilization.

Step 2: Identify Processes Using the Most Memory

Tool: Task Manager → Processes

Sorted running processes by memory usage to identify applications consuming the most RAM.

Highest reported memory consumers:

Process	Memory Usage
Microsoft Edge	1,537 MB
Phone Link	106.6 MB
Microsoft Defender Antimalware Service	98 MB

Finding: Microsoft Edge was the largest memory consumer among the processes identified during this review.

Purpose: Identify applications that may contribute to high memory utilization.

Step 3: Examine Installed Memory

Tool: Task Manager → Performance → Memory

Reviewed the system’s installed RAM and current memory usage.

Observations:

* Installed RAM: 8 GB.
* Reported memory in use: approximately 7.8 GB.

This suggested limited available memory at the time of the observation.

Finding: Memory utilization warranted further investigation because the system appeared to have limited available RAM.

Note: The initial Processes reading showed approximately 85–92% utilization, while the later Performance review reported approximately 7.8 GB in use. These were observations taken at different points and should not be treated as an identical measurement.

Step 4: Review Disk Activity

Tool: Task Manager → Performance → Disk 0 (C:)

Reviewed disk activity and active time.

Observations:

* Active time fluctuated between approximately 0% and 1%.

Finding: Disk activity was low during the observation.

This did not establish that the disk was healthy or rule out storage-related performance problems. It only described activity at the time of the review.

Step 5: Review Startup Applications

Tool: Task Manager → Startup apps

Reviewed applications configured to launch when Windows starts.

Observations:

* Approximately 15 startup applications were listed.
* 7 applications were enabled.
* 8 applications were disabled.
* OneDrive displayed a High startup impact.
* Other entries displayed impact levels such as Not measured, None, or Medium.

Finding: OneDrive was identified as having a High startup impact.

No startup applications were disabled or uninstalled during the investigation.

Purpose: Identify applications that may affect startup performance and determine whether further review is necessary.

Step 6: Review Available Storage

Tool: Windows Settings → System → Storage

Reviewed the storage overview.

Observations:

* Used storage: 45.9 GB.
* Available storage: 11.3 GB.

Finding: Available storage was relatively limited compared with the reported used storage.

Further investigation would be needed to identify which files or applications account for the storage usage before recommending cleanup.

No files or applications were deleted during this exercise.

6. Consolidated Investigation Findings

Area Investigated	Observation	Assessment
CPU	Approximately 9–20%	No unusually high CPU usage observed during the checks
Memory	8 GB installed; approximately 7.8 GB reported in use	Potential memory pressure
Processes	Edge used approximately 1,537 MB	Largest identified memory consumer
Disk Activity	Approximately 0–1% active time	Low activity during observation
Startup Apps	7 enabled; OneDrive had High impact	Further review may be useful
Storage	45.9 GB used; 11.3 GB free	Limited available storage warrants review

7. Analysis

The investigation identified two areas that warrant additional attention:

1. Memory utilization

The system had 8 GB of installed RAM, with approximately 7.8 GB reported in use during the Performance review.

High memory utilization can contribute to sluggish application performance, particularly when multiple applications are running simultaneously.

2. Available storage

The storage review showed approximately 11.3 GB of available space.

Limited available storage can affect system maintenance, updates, and application operations. However, the investigation did not establish that storage limitations caused the reported symptoms.

Other observations, including low disk activity during the review and moderate CPU utilization, did not independently identify a root cause.

8. Recommended Next Steps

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

9. Ticket Status and Outcome

Status: Open — Pending Further Investigation

The initial troubleshooting investigation was completed.

However:

* A confirmed root cause was not established.
* No corrective changes were implemented.
* The reported performance issue was not verified as resolved.
* Additional investigation is required before recommending a permanent solution.

Outcome: Initial system performance assessment completed. Findings documented, potential areas of concern identified, and additional troubleshooting steps recommended.

The ticket should remain open until the underlying issue is diagnosed and an appropriate resolution is verified.

10. What I Learned

Through this exercise, I practiced:

* Navigating Windows Task Manager.
* Understanding CPU, memory, disk, and network utilization.
* Identifying processes consuming system memory.
* Reviewing installed RAM and memory usage.
* Examining startup applications.
* Checking available storage through Windows Settings.
* Collecting and documenting technical evidence.
* Distinguishing between an observation, a potential cause, and a confirmed diagnosis.
* Recognizing when further troubleshooting or escalation is necessary.

Most importantly, I learned that effective IT support involves following a systematic troubleshooting process rather than immediately assuming what is wrong or making changes without evidence.

11. Evidence and Screenshots

The following screenshots document the investigation steps.

Evidence	Description
01	Initial Task Manager resource utilization
02	Processes sorted by memory usage
03	Performance — Memory
04	Performance — Disk
05	Startup applications
06	Windows Storage overview

Screenshots are stored in the screenshots/ directory within this project.

12. Conclusion

This project demonstrates a foundational help desk troubleshooting workflow using Windows 11.

Although the investigation did not produce a confirmed resolution, it established a baseline, identified areas requiring additional attention, and documented the next steps.

A successful IT support investigation does not require guessing at a solution. It requires gathering accurate information, analyzing the evidence, documenting findings, and knowing when to continue troubleshooting or escalate an issue.

Project 01 completed: Initial investigation and documentation.