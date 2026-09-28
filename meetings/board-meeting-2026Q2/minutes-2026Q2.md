# Redox OS Board Meeting 2026Q2 Minutes

The Redox OS Board Meeting for 2026Q2 took place on June 30, 2026 at 12:00 MST (UTC-6).
A [video of the meeting](https://youtu.be/DF1FwhDUo2o?si=lqV-QpVhOIWyS8UL) is posted on the [Redox OS YouTube Channel](https://www.youtube.com/@RedoxOS).

## Attendance

- Ron Williams, president: Present
- Jeremy Soller, vice president and treasurer: Present
- Alberto Souza, secretary: Absent, excused
- Mathew John Roberts, director: Present

## Minutes from last meeting

Resolved: The minutes from the Redox OS Board Meeting 2026Q1 were accepted.
The [minutes](https://gitlab.redox-os.org/redox-os/nonprofit/-/blob/970cc790ed4fc3a2dfa33bf66f49149212e49209/meetings/board-meeting-2026Q1/minutes-2026Q1.md)
are available in the nonprofit repository on GitLab.

## 2025 Financials

We do not have the 2025 Financials ready for review yet.

## 2026 Budget

We currently have $19,100 in net cash.
We have about $1,000 in other accounts, including some Bitcoin and Ethereum.
We have $2,200 in USDC.
We don't currently have a way of withdrawing crypto,
so if a large crypto donation is received, it will take some time to access it.

Our monthly income is roughly $900.
We have monthly expenses of about $3,100, and a little under $7,000 in RSoC commitments.

We have enough current cash and income to last until roughly the beginning of November.

Since our last meeting, we have added the following financial commitments.
- Mathew is receiving $1,100 per month over the course of six months, for a total commitment of $6,600.
- Akshit Gaur was awarded one of our RSoC projects, worth a total of $5,500.
- huayra1 was awarded our second RSoC project, worth a total of $5,100.

Jeremy has committed to providing $5,100 from past donations to cover huayra1's RSoc project, if needed,
which should give us enough cash to finish the year.
However, we are spending significantly more this year than we are raising.

## AI Policy and Developer Certificate of Origin

Jeremy has recommended, and we have adopted, an AI policy, which is now included
on the CONTRIBUTING.md page. The Developer Certificate of Origin,
from developercertificate.org, is also now a required certification for all contributions.

These policies were agreed to and adopted by the board via Matrix.

## Fundraising

Ron: Our ability to increase donations to the Redox organization has
not produced much results, but we have been successful with funding for projects by NLnet.

We have two NLnet-funded projects running right now, and a third, larger one, has just been approved.

The Capability-based Security project is making good progress.
NLnet gave us permission to add scope to the Capability-based Security project.

The Ring Buffers project completed the main architecture challenge
of providing a Ring Buffer API for schemes.
There are several other important challenges,
including improvements to our Async Driver support,
and Direct Switching to bypass the scheduler.

The new project, "Virtualized Redox", provides a broad umbrella for work related to running Redox in a VM,
acting as a safe virtualized OS.
Work that has been discussed with NLnet is:
- Networking improvements, to be done by Anhad
- virtio-fs, and possibly other virtualization infrastructure, to be done by MJ
- POSIX-compliance work and WASI support and testing, to be done by Auronandace
- RedoxFS work, to be done by me

NLnet is taking a break from funding development projects for a few months,
and the NGI Zero program, which has been running for several years, is coming to an end.
After they have done a retrospective analysis,
they will be starting a new grant program called "Open Internet Stack",
and its first theme fund, "Restack", has EUR 7M over 4 years,
with similar project size to the NGI Zero grants.

I had an action item to ensure our donor's names are kept up to date on the website,
but I did not do that.

I had an action item to contact Vitalik Buterin.
He is now funding "privacy tech", with $45M set aside.
It's called "Gitcoin", but I don't think it has anything to do with Git.
It seems like it is just a newsgroup structure, where you post messages.

Action: Ron to investigate Gitcoin.

Rust Foundation has a program to support development.

Action: Ron to follow up with Ernest.

We discussed changing our tier definitions in Patreon,
and other ways to push for more funding.
There was no specific action item.

## Development Activities

We are in theory working towards a release, but there is no specific cut-off or any mandatory feature set.
There are a few important items that need to be well tested, and have all the bugs worked out.
In some cases, there is more than one project that may be causing a bug, and its hard to know who should be responsible to fix it.

We have a "Bad File" error that was showing up under lots of circumstances, and it seems like a race condition.
It is definitely showing up in the File Manager, especially when using the search feature.
I think there is also an OOM bug that we may want to address.

willnode is working on improving the build system and ensuring we have reliable builds.
He is also working on the packaging system and installer to make sure they are stable for the release.

We have substantial changes from the Capabilities project that are ready to integrate.
File descriptors are no longer allocated in the kernel,
everything should now be using the new Capability representation.
Action: Jeremy to follow up with Ibuki to start integrating his work?

- Scheduler
The new Scheduler is one of RSoC projects. The EEVDF scheduler is mostly implemented,
and last I saw, Akshit was looking for further scheduler-related optimizations that would benefit performance.
System optimization still has to be done - selecting priorities for different services to optimize performance.

- ptyd and huayra's other work
huayra1 is working initially on ptyd. His first objective was to fix `ttyname` and related functionality.
That has been fixed and should be working.

We will be working to clarify the goals for this milestone and the next one.

POSIX compliance is Mathew's area, so I will turn it over to him to give an update.
Do you want to talk about progress on POSIX compliance, how you are tracking things,
or any suggestions on how we could do better?

Jeremy provided an update on graphics work, in particular the challenges
for full Wayland support, such as lack of udev support.

## Action Items

- Coordinating Contributors - Mathew has been doing this for POSIX-related work.
- Website - Our website needs more content review.
Action: Ron to review, add additional links such as Careers, Governance, and such. No progress yet.
- 2024/2025 Financials - Action: Ron to choose an accounting system and provide the financials.

## Agenda for next meeting

The next board meeting, to take place no later than September 30, will include the following agenda items.

- Approval of the minutes of this meeting
- Report on fundraising
- Report on development
- Report on action items

The meeting concluded at 1:45pm MDT.
