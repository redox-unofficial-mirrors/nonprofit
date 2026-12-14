# Redox OS Board Meeting 2026Q3 Minutes

The Redox OS Board Meeting for 2026Q3 took place on September 28, 2026 at 10:10 MDT (UTC-6).
A [video of the meeting](https://youtu.be/olX4ZnvnC9I?si=s2YY8QoJa1WuYoxK) is posted on the [Redox OS YouTube Channel](https://www.youtube.com/@RedoxOS).

## Attendance

- Ron Williams, president: Present
- Jeremy Soller, vice president and treasurer: Present
- Alberto Souza, secretary: Present
- Mathew John Roberts, director: Present

## Minutes from last meeting

Resolved: The minutes from the Redox OS Board Meeting 2026Q2 were accepted.
The [minutes](https://gitlab.redox-os.org/redox-os/nonprofit/-/blob/main/meetings/board-meeting-2026Q2/minutes-2026Q2.md)
are available in the nonprofit repository on GitLab.

## 2025 Financials

We do not have the 2025 Financials ready for review yet.
We will need to get some help with accounting at some point.

## 2026 Budget

We currently have $9,444 in net cash, excluding crypto.
Our monthly income is roughly $900.
We have monthly expenses of about $3,100, and possibly $2,000 in RSoC commitments.
We have enough current cash and income to last until roughly the beginning of November.

## Fundraising

Release 0.10.0 should be a way to push for attention.
We should make a list of places where we can put the message out.
When the release is ready, we should ask the community for help to get the word out,
and to identify places where we can promote Redox.

We should have a pre-release version for reviewers to try,
to get feedback privately and to do everything we can to make sure
it is working for them.

Regarding RustConf, I (Ron) presented a brief update on Redox progress.
We have lots of fans in the Rust community that made a point of saying hello.

Ernest, who has been my main contact with the Rust foundation, is no longer with them.
He was let go as part of a restructuring of their partner relations.
Ernest spent a lot of time at RustConf introducing me to people,
including the NVIDIA developer relations person Ankit Patel.
I also met with Tina Krauss who will be our new contact with the Rust foundation.

I got to speak with Mathias Brossard from ARM. I previously met him at
RustConf in 2024. He is very keen on library kernels (unikernels).
I hope to speak with him more about Redox's virtualization efforts.

The Rust Foundation has the "Rust Innovation Labs" program, which is the main
opportunity for us to get help from them.
They can provide some server resources for us.

The Rust language is accepting AI-based contributions,
and is dealing with security by doing AI-based reviews,
as well as possibly delaying release of new crates for a short time
to allow for outside security reviews.

We should consider analyzing our dependencies and ensuring we manage
and minimize the set of crates we depend on.

Redox is a project about human ingenuity and creativity, and we will continue to be
a no-AI project in the future.

Regarding NLnet projects, the Ring Buffers project is complete.
Anhad stepped in and collaborated with Ibuki really well.
4lDO2 also completed some significant performance work.

We have additional funding for Ibuki for Capsicum-style rights.

The Virtualized Redox project is underway.
MJ has finished virtio-fsd work subject to review from bjorn3.
We have additional funding for MJ to work on other virtualization features
to support Cloud Hypervisor as a virtual machine.

Auronandace is working on wasmtime support and controlling terminal
and has made good progress.
Ron needs to work Auronandace more on controlling terminal.

Anhad will be working on network support later this year.
I'm still hoping to do RedoxFS work as well.

NLnet is accepting applications for their new Restack fund
"to build a healthy open internet stack".
The application deadline for the first round is November 3,
and there will be a new deadline every two months after, until 2030.

Ron had an action item to keep our donors' names up to date on the website.
That has not been done yet.
Action: Ron to update donor list.

Ron had an action item to contact Vitalik Buterin. His fund, "Gitcoin",
is mainly for blockchain and Ethereum software.
Gitcoin uses a voting system to choose who to donate to.
We plan to follow up once the new release is ready.
Action: Ron to submit proposal to Gitcoin after the next release.

Our T-Shirt sales have been moved from Teespring to Amaze Commerce.
It's the same company, but the website is different.
Action: Ron to set up Hoodie and Mug sales.

## Development Activities

We continue working towards Release 0.10.

One of our important items was to ensure that CI was working across more of our projects,and for the most part, it is.
In the kernel and in base there were some assumptions about the hardware
derived from writing things for virtualization.
Jeremy ran the latest build on 12 different computers. and had good results.
The intel graphics driver is working as expected and wasn't breaking things
on the systems that weren't fully supported yet.
A lot of systems require ACPI and various AML features for keyboard and touchpad input.
Networking is hit or miss based on what ethernet the system has.
But getting to a desktop is mostly fixed. 

Jeremy can potentially set up real hardware testing for CI.
He has a few systems that can do that but most of them are ARM systems that we
don't support yet but some are x86.

Action: Jeremy to investigate setting up automated testing on real hardware.

Action: Jeremy to merge MJ's virtio-fsd work.

Action: (Willnode?) we should pull the latest ACPI crate from rust os dev.

## Action Items

Ron: The following action items have been previously identified.
If anyone has anything to report on these items, please let me know.

Action: Ron to review the website content, add additional links such as Careers, Governance, and such. No progress yet.
2024/2025 Financials - Action: Jeremy and Ron to discuss a way forward.

## Agenda for next meeting

The next board meeting, to take place no later than December 31, will include the following agenda items.

- Approval of the minutes of this meeting
- Report on fundraising
- Report on development
- Report on action items

The meeting concluded at 11:28am MDT.
