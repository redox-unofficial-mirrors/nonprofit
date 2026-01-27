# Redox OS Board Meeting 2025Q3 Minutes

The Redox OS Board Meeting for 2025Q4 took place on December 16, 2025 at 19:00 UTC.
A [video of the meeting](https://www.youtube.com/watch?v=reIj8uKvADg) is posted on the Redox OS YouTube Channel.

## Attendance

Ron Williams, president
Jeremy Soller, vice president and treasurer
Alberto Souza, secretary
Mathew John Roberts, director

## Minutes from last meeting

Resolved: The minutes from the Redox OS Board Meeting 2025Q3 were accepted.
The [minutes are available](https://gitlab.redox-os.org/redox-os/nonprofit/-/blob/main/meetings/board-meeting-2025Q3/minutes-2025Q3.md?ref_type=heads)
in the nonprofit repository on GitLab.

## Recent Decisions

The following decisions of the board, made via Matrix since the previous meeting, were confirmed.

Resolved: Trademark - We have adopted a trademark policy for the name Redox OS.
The [trademark policy](https://gitlab.redox-os.org/redox-os/redox/-/blob/master/TRADEMARK.md?ref_type=heads) is available in the Redox repository on GitLab.

Resolved: Remote.com - We have adopted Remote.com as our contract management website for developers that we hire as contractors.

Resolved: FOSDEM - Ibuki has had his proposal to present at FOSDEM accepted.
He will be presenting on February 1st in Brussels.
We are hoping to have the trip funded partly by NLnet,
but nonprofit will fund his trip if not otherwise covered.

Resolved: Anhad - Anhad is our Southern Hemisphere Summer of Code contributor.
Rather than have a narrowly-defined RSoC project,
we have engaged him as a contractor to work generally on improving Redox,
with a goal of self-hosting development.

## Financial Status

The 2024 Financial Report was not provided due to Ron's lack of availability.

The current financial status is as follows.

| Account          |     Balance |
| :--------------- | ----------: |
| Checking account |  $16,155.60 |
| Wise             |   $7,055.92 |
| Other accounts   |     $110.25 |
| Cryptocurrencies |   $3,994.28 | 
| Credit card      |  ($2,113.35)|
| Total            |  $25,202.70 |

We have $3,500 expected from NLnet,
although some work remains to be completed.

Our monthly income from donations is approximately $560.

We have roughly $13,000 in planned one-time expenses,
and monthly expenditures approximately $2,050.

With our current cash flow, we have enough to sustain us until September.

We are working with Jeremy to obtain additional funds from past donations,
to allow us to keep funding the team and to provide funds for RSoC.

## Report on Development

Wildan has made lots of improvements to the build system,
and has also improved the developer experience during build,
and many other things.

We have not yet found a full-time developer.
Action: Ron to update the job description.

Two of our Summer of Code projects did not produce a result,
and neither participant has claimed payment.

Ibuki's Summer of Code project completed successfully, and Ibuki is now working on
an NLnet-funded project for Capabilities, along with 4lDO2.
We have another NLnet project underway for Ring Buffer I/O,
and Ibuki has done some work on that.
Ellen has left the project.

The Signals project is almost done. Some of the funding that was to go to the nonprofit
was redirected to 4lDO2 to recognize his work.

We have applied for a larger grant from NLnet, but that grant is on hold for now.
It has been rewritten in line with their feedback, so it is about
Redox being hosted in QEMU, as a safe container.
We don't have a developer to work on that right now.

There's a new proposal for Ibuki for the summer to continue improving
Capability-based Security and to support the WASI cap-std crate.

Jeremy will try to provide additional funds, keeping total donations below $50,000,
so we don't have to provide detailed, more expensive, financial reporting.

OpenSats is a source of funds that is focused on Bitcoin, Nostr, and related projects.
They pay developers in Bitcoin. So that may be an opportunity if someone is interested.

Jeremy suggests we reach out to the creator of Ethereum, Vitalik Buterin,
who has been funding projects that match his interests.
We should also discuss Futo.org.

Jeremy thinks it's not clear that there is an opportunity for AI-related funding for Redox.
We need to focus on security and reliability more than on AI.
The Capability-based Security project should allow us to provide stronger guarantees
than in the past.

There are some small things that we can improve to greatly impact performance.
Tickless kernel and timer granularity, context switching, direct context switching,
are areas to work on.

Fil-C is a memory-safe version of C that crashes when you have a memory error.
It is runtime detection, so there is a runtime cost, and it is prone to crashes,
so Redox is competing with Linux and Fil-C rather than Linux as it is.

We need to look at using Contain more, and to sandbox applications by default.

There are concerns about the safety of VirtIO drivers, including for graphics,
where privilege escalation on the host can happen.

Graphics support is another key area for us, but it is a long-term project.
It will be difficult to attract a developer who is focused on graphics acceleration,
because most are employed by companies to improve the performance of their hardware.
Intel is the only company providing decent documentation for graphics.
NVIDIA's Open GPU Kernel Module might be easier to support, as well as their NOVA driver.
Vulkan is also a good opportunity for acceleration.

We need to improve our testing workflow so developers can make improvements and test them quickly.

## Action Items

The following actions items have been identified and are carried over.

- Coordinating Contributors - Action: Ron to try using GitLab Projects.
- Website: Wildan has updated it. Ron to review.
- Redox Trademark - Completed, thanks Jeremy.
- 2024 Financials - Ron to complete. Still to be done.

## Agenda for the Next Meeting

We will be holding our elections for Board of Directors in January.
Ron would like to add one more director who is a very technical person,
but it's not urgent. We need to request voluteers.

Other items:
- Approval of the minutes of this meeting
- Report on finances
- Report on development
- Report on action items

The meeting was adjourned at 18:18 UTC.