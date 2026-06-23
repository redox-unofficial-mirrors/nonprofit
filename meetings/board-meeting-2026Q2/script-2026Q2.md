Board Meeting Script 2026Q2

## Preamble

President: Welcome to our board meeting for the second quarter of 2026.

## Call to order

President: I call the meeting of the Board of Directors of Redox OS to order.

## Attendance

Ron: When I state your name please acknowledge your presence.

- Ron Williams: Present
- Jeremy Soller: Present
- Alberto Souza: Present
- Mathew John Roberts: Present

Ron: We have a quorum.

## Minutes from last meeting

Ron: The minutes from the previous board meeting have been provided to you.
Are there any corrections?

Ron: If there are no corrections...

Ron: The minutes are approved as distributed.

## 2025 Financials

Ron: We do not have the 2025 Financials ready for review yet.
I want to set up an accounting system and get the data entered,
but I have not made any progress on that.
I have not been very available over the last several months.

Ron: Any questions or concerns before we move on?
(state your question or concern, if you have any)

## 2026 Budget

Ron: Can I get a motion to discuss the 2026 budget?

Alberto: Moved.

Mathew: Seconded.

Ron: We currently have $19,100 in net cash.
We have about $1,000 in other accounts, including some Bitcoin and Ethereum.
We have $2,200 in USDC.
We don't currently have a way of withdrawing crypto,
so if a large crypto donation is received, it will take some time to access it.

Our monthly income is roughly $900.
We have monthly expenses of about $3,100, and a little under $7,000 in RSoC commitments.

We have enough current cash and income to last until roughly the beginning of November.

Ron: Since our last meeting, we have added the following financial commitments.
- Mathew is receiving $1,100 per month over the course of six months, for a total commitment of $6,600.
- Akshit Gaur was awarded one of our RSoC projects, worth a total of $5,500.
- huayra1 was awarded our second RSoC project, worth a total of $5,100.

These amounts are included in the cashflow calculations just mentioned.

Jeremy has committed to providing $5,100 from past donations to cover huayra1's RSoc project, if needed,
which should give us enough cash to finish the year without running out of cash.
However, we are spending significantly more this year than we are raising.

These expenditures were approved by the board via discussion on Matrix.

Ron: Are there any concerns regarding the approval of these expenditures
(state your objections to the approval, if you have any)

Ron: If there are no concerns...

Ron: The funding for Mathew, Akshit, and huayra1 as described, is approved,
with Jeremy to provide $5,100 from past donations if needed.

## AI Policy and Developer Certificate of Origin

Ron: Can I get a motion to discuss the AI Policy?

Mathew: Moved.

Jeremy: Seconded.

Ron: Jeremy has recommended, and we have adopted, an AI policy, which is now included
on the CONTRIBUTING.md page. The Developer Certificate of Origin,
from developercertificate.org, is also now a required certification for all contributions.

These policies were agreed to and adopted by the board via Matrix.

Ron: Are there any concerns regarding the approval of these policies?
(state your objections to the approval, if you have any)

Ron: If there are no concerns...

Ron: The AI Policy and requirement for a certificate of origin are approved.

Ron: Are there any questions about the new policies?

## Fundraising

Ron: Can I get a motion to discuss fundraising?

Mathew: Moved.

Alberto: Seconded.

Ron: Our ability to increase donations to the Redox organization has
not produced much results, but we have been successful with funding for projects by NLnet.

We have two NLnet-funded projects running right now, and a third, larger one, has just been approved.

The Capability-based Security project is making good progress.
There are some areas that Ibuki will need a bit of guidance on,
and 4lDO2 has been doing that, providing the design for key elements and recommending kernel changes.
We made a request for a follow-up grant for Ibuki,
but instead NLnet gave us permission to add scope to the Capability-based Security project.
We have not yet made that request.

The Ring Buffers project completed the main architecture challenge
of providing a Ring Buffer API for schemes.
There are several other important challenges,
including improvements to our Async Driver support,
and Direct Switching to bypass the scheduler.
Much of that work was planned for 4lDO2 to do in April and May,
but he had an unexpected opportunity to do an important project at university.
So I need to go back to NLnet and ask for more time for 4lDO2,
at least through the end of August.
I am also looking at how we can offload more of that work from 4lDO2,
as his time will be in high demand and he has only a narrow window of availability.

The new project, "Virtualized Redox", provides a broad umbrella for work related to running Redox in a VM,
acting as a safe virtualized OS.
Work that has been discussed with NLnet is:
- Networking improvements, to be done by Anhad
- virtio-fs, and possibly other virtualization infrastructure, to be done by MJ
- POSIX-compliance work and WASI support and testing, to be done by Auronandace
- RedoxFS work, to be done by me

The exact breakdown of the budget is still to be determined,
but we have most of the planning ready to share with NLnet.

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
Some of this money has been allocated, but there is lots left in the fund.
The mechanism for applying didn't make sense at first glance.
It's called "Gitcoins", but I don't think it has anything to do with Git.
It seems like it is just a newsgroup structure, where you post messages.
Alberto, perhaps you could have a look and see if you can find any examples of people applying and receiving a grant?
I will follow up as well.

Are there any concerns or questions?

## Development Activities

Ron: Can I get a motion to discuss Development Activities?

Alberto: Moved.

Jeremy: Seconded.

Ron: We are in theory working towards a release, but there is no specific cut-off or any mandatory feature set.
There are a few important items that need to be well tested, and have all the bugs worked out.
In some cases, there is more than one project that may be causing a bug, and its hard to know who should be responsible to fix it.

We have a "Bad File" error that was showing up under lots of circumstances, and it seems like a race condition.
It is definitely showing up in the File Manager, especially when using the search feature.
I think there is also an OOM bug that we may want to address.
I haven't checked the issues list recently.

willnode is working on improving the build system and ensuring we have reliable builds.
He is also working on the packaging system and installer to make sure they are stable for the release.

Mathew, do you have anything to add regarding the current state and getting ready for the release?

We have substantial changes from the Capabilities project that are ready to integrate.
File descriptors are no longer allocated in the kernel,
everything should now be using the new Capability representation.
There are no externally visible benefits to this new representation,
but this is now the platform on which we can build the rest of the Capabilities functionality going forward.
Jeremy, can you follow up with Ibuki to start integrating his work?

I'm not sure on the status of the Ring Buffers work, if there is anything pending.
We should be able to have Ring Buffer I/O between RedoxFS and the disk driver.
I will follow up with Ibuki this week.

- Scheduler
The new Scheduler is one of RSoC projects. The EEVDF scheduler is mostly implemented,
and last I saw, Akshit was looking for further scheduler-related optimizations that would benefit performance.
I'm not sure how much of EEVDF has been submitted as MRs right now,
but it should be ready or close to ready.
System optimization still has to be done - selecting priorities for different services to optimize performance.
There may be different parameters for a server compared with a desktop system.

- ptyd and huayra's other work
huayra1 is working initially on ptyd. His first objective was to fix `ttyname` and related functionality.
That has been fixed and should be working.
Note that this does not address the tracking of the Controlling Terminal,
which is currently part of the Virtualized Redox project.

He also had a goal of improving ptyd performance,
but there is too much going on when writing to the terminal,
including writing to frame buffers and other things,
so he is focusing on improving performance in other areas of ptyd, as a proof of concept,
even though they are not performance-critical areas.
We will be working later this week or early next week to clarify the goals for this milestone,
and the next one, which is to document and polish ptyd.

Following that, he will take a look at implementing libm using Rust compiler built-ins.

POSIX compliance is Mathew's area, so I will turn it over to him to give an update.
Do you want to talk about progress on POSIX compliance, how you are tracking things,
or any suggestions on how we could do better?

Jeremy, do you have any updates on Graphics and GPU work?

## Action Items

Ron: Can I get a motion to discuss other action items?

Mathew: Moved.

Alberto: Seconded.

Ron: The following action items have been previously identified.
If anyone has anything to report on these items, please let me know.

- Coordinating Contributors - Mathew has been doing this for POSIX-related work.
- Website - Our website needs more content review.
Action: Ron to review, add additional links such as Careers, Governance, and such. No progress yet.
- 2024/2025 Financials - Action: Ron to choose an accounting system and provide the financials.

Are there any other action items?

## Agenda for next meeting

I would like to propose the following agenda for the next board meeting, to take place no later than September 30.

- Approval of the minutes of this meeting
- Report on fundraising
- Report on development
- Report on action items

Ron: Is there any other business to discuss at this time?

Ron: There being no other business, can I get a motion to adjourn?

Alberto: Moved.

Mathew: Seconded.

Ron: It is moved and seconded that we adjourn. Those in favor say Aye, those opposed say No.

Alberto: Aye.

Mathew: Aye.

Jeremy: Aye.

Ron: The Ayes have it, the meeting is adjourned.