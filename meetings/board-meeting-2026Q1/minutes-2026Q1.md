# Redox OS Board Meeting 2026Q1 Minutes

## Preamble

The Redox OS Board Meeting for 2026Q1 took place on January 27, 2026 at 12:15 MST (UTC-7).
A [video of the meeting](https://www.youtube.com/watch?v=Ju-Fv8ftFGQ) is posted on the Redox OS YouTube Channel.

## Attendance

Ron: When I state your name please acknowledge your presence.

- Ron Williams, president: Present
- Jeremy Soller, vice president and treasurer: Present
- Alberto Souza, secretary: Present
- Mathew John Roberts, director: Present

## Minutes from last meeting

Resolved: The minutes from the Redox OS Board Meeting 2025Q4 were accepted.
The [minutes](https://gitlab.redox-os.org/redox-os/nonprofit/-/blob/main/meetings/board-meeting-2025Q4/minutes-2025Q4.md?ref_type=heads)
are available in the nonprofit repository on GitLab.

## Elections of Directors

As required by the Bylaws, the Redox OS nonprofit elects its directors and officers each year.
An officer is someone who performs duties on behalf of the board, while a director is a voting member of the board.

Redox officers are also directors, so as we elect our officers, we are also electing them as members of the board.
In particular, the president presides over board meetings and the vice-president acts in the president's place if the president cannot attend a board meeting.

Ronald Williams was elected president and director.
Jeremy Soller was elected vice president, treasurer, and director.
Alberto Souza was elected secretary and director.
Mathew John Roberts was elected director.

There were no dissenting votes.

## 2025 Financials

2024 and 2025 Financials are not ready for review.
We need to select and set up an appropriate accounting system.

## 2025 Budget

The [budget for 2026](https://gitlab.redox-os.org/redox-os/nonprofit/-/blob/main/finances/budget-2026.md?ref_type=heads)
was presented. It is available in the nonprofit repo on GitLab.

We have two ongoing NLnet projects that are not included in the budget.

The budget was adopted.

## Fundraising

Donations from individuals are fairly low and not growing.
Jeremy's excellent presentation at RustConf did not produce more donations,
although I think we did get several new contributors as a result.

We need to think of ways to increase donations from our supporters.
Action: Ron to investigate ways to keep our donor list up to date.

We have a couple of NLnet-funded projects running right now,
The Capability-based Security project gives us the infrastructure to implement Capsicum-like security.
And the Ring Buffer project should help us improve our driver performance significantly,
as well as putting us in a good spot for WASI's async I/O model.

We have one proposal to NLnet that is in a holding pattern,
but they are kind enough to keep it in their pipeline.
That proposal is to improve Redox as a hosted OS running on QEMU and possibly bhyve.
I'm considering volunteering myself for the project, as the proposal in its very first form was written with me as the developer.

We have a proposal into NLnet for Ibuki to continue the work on Capabilities to improve compatibility with Capsicum,
and to support WASI's cap-std API.

And Anhad is applying for a grant to work on our network stack.

It was decided not to pursue Google Summer of Code.

## Development Status

We have concerns about the stability of some of the work that is being merged.
Jeremy wants to do more testing on real hardware and with more cores.
We would also like to set up more sophisticated automated testing,
to find some of these bugs earlier.

There was a lengthy discussion about automated testing on real hardware,
with Jeremy proposing ideas about network booting and building an Arduino-based
device to control the test hardware.

## Action Items

The following action items have been previously identified.

- Coordinating Contributors - Action: Ron to try to use GitLab Projects.
- Website - Action: Ron to review the website content, add additional links such as Careers, Governance, and such.
- 2024/2025 Financials - Action: Ron to complete.

Additional action items from last meeting:
Action: Ron to update the job description.
Action: Ron to reach out to the creator of Ethereum, Vitalik Buterin,
who has been funding projects that match his interests.

AI Policy: Action: Jeremy to develop an AI policy.

## Agenda for next meeting

The following agenda for the next board meeting, to take place no later than June 30, was proposed.

- Approval of the minutes of this meeting
- Report on fundraising
- Report on development
- Report on action items

The meeting was adjourned at 12:55pm MST.