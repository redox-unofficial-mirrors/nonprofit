# Board Meeting Script 2025Q4

## Preamble

President: Welcome to our board meeting for the fourth quarter of 2025.

## Call to order

Ron: I call the meeting of the Board of Directors of Redox OS to order.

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

## Recent Decisions

Ron: The following decisions were confirmed by vote in the Nonprofit room on Matrix.

- Trademark - We have adopted a trademark policy for the name Redox OS.
The primary goal of the policy is to prevent deceptive use of the name Redox OS.
A trademark should act as an adjective when describing the organization or the software.
So people should say "the Redox OS operating system" or just Redox OS, but not "the Redox operating system".
The name Redox is in use by many other products and projects,
and we don't want to get into any conflicts.

- Remote.com - We have adopted Remote.com as our contract management website for developers that we hire as contractors.
They handle international contracts, and also support international employees, when we get to the point of hiring them.

- FOSDEM - Ibuki has had his proposal to present at FOSDEM accepted.
He will be presenting on February 1st in Brussels.
We are hoping to have the trip funded at least partly by NLnet,
but nonprofit will fund his trip if not otherwise covered.

- Anhad - Anhad is our Southern Hemisphere Summer of Code contributor.
Rather than have a narrowly-defined RSoC project,
we have engaged him as a contractor to work generally on improving Redox,
with a goal of self-hosting development.

Ron: Are there any comments, concerns or objections to these decisions?

Ron: If there are no objections...

Ron: These items are confirmed as adopted.

## Financial Status

Ron: Can I get a motion to discuss our financial status?

Jeremy: Moved.

Alberto: Seconded.

Ron: The 2024 Financial Report has not been completed,
due to my lack of availability.
I have asked Mathew to help out,
and he will be collaborating with me to try to get the Financials completed.

Here are our current account balances, in US dollars.

| Account          |     Balance |
| :--------------- | ----------: |
| Checking account |  $16,155.60 |
| Wise             |   $7,055.92 |
| Other accounts   |     $110.25 |
| Cryptocurrencies |   $3,994.28 | 
| Credit card      |  ($2,113.35)|
| Total            |  $25,202.70 |

We have about $3,500 expected from NLnet,
although some work remains to be completed.

Our monthly income from donations is approximately $560.

We have roughly $13,000 in planned one-time expenses,
and monthly expenditures approximately $2,050.

With our current cash flow, we have enough to sustain us until September.

We are working with Jeremy to obtain additional funds from past donations,
to allow us to keep funding the team and to provide funds for RSoC.

Ron: Are there any questions about the financial status?

## Development Status

Ron: Can I get a motion to talk about development status?

Jeremy: Moved.

Mathew: Seconded.

I will just be describing the state of funded work.
We appreciate the contributions of our volunteers,
but that is outside the scope of the Nonprofit.

Wildan has made lots of improvements to the build system,
and greatly improved our success rate with the overnight package and image builds.
He is also improving the developer experience during build,
and has improved the package manager,
dependency handling, and many other things.

We have not yet found a full-time developer.
We will need to discuss strategy to ensure we hire the right person.

Two of our Summer of Code projects did not produce a result this year.
Neither of those participants has made any claim for payment.

We have three NLnet-funded projects under way
- POSIX-style Signals and Process Management, which is almost concluded.
- Capability-based Security, which has some essential parts almost ready to be merged,
but which has some more advanced work remaining.
- Ring Buffer I/O, which has a limited prototype,
with more development to get under way shortly.
- Ibuki and 4lDO2 are doing the work on Capability-based Security and Ring Buffer I/O.
The work will be ongoing until some time in the spring.
- Ellen was originally working on Ring Buffers, but she has now left the project.

Anhad is working on self-hosting development.
He has found and fixed several bugs that were causing make and compiling to hang.
There is still a decent-sized list of items to get through,
but this represents real progress towards self-hosting.

We have two proposals to NLnet that are pending.
- A larger proposal for Redox as a hosted container
- A proposal for Ibuki to work on improving our compatibility with BSD-style capability-based security, and to support WASI's cap-std library.

Are there any questions about development status?

## Action Items

Ron: Can I get a motion to discuss other action items?

Jeremy: Moved.

Alberto: Seconded.

Ron: The following action items have been previously identified.
If anyone has anything to report on these items, please let me know.

- Coordinating Contributors - I have not yet tried to organize any team projects.
Action: Ron to try to use GitLab Projects.
- Website - Wildan has updated our home page with a no-Javascript responsive design.
Action: Ron to review add additional links such as Careers, Governance, and such.
- Trademark - That's completed. Thanks Jeremy.
- 2024 Financials - Action: Ron and Mathew to complete and review.

Are there any other new items?

## Agenda for next meeting

We will be holding elections for the board of directors in January.
I would like us to find one more director, but it is not urgent,
as we can work quite effectively with the directors we have.

But we should announce that we are open to volunteers and nominations.

I would like to propose the following agenda for the next board meeting, to take place no later than December 31.

- Approval of the minutes of this meeting
- Election of directors
- Report on finances
- Report on development
- Report on action items

Ron: Is there any other business to discuss at this time?

Ron: There being no other business, can I get a motion to adjourn?

Alberto: Moved.

Jeremy: Seconded.

Ron: It is moved and seconded that we adjourn. Those in favor say Aye, those opposed say No.

Alberto: Aye.

Jeremy: Aye.

Mathew: Aye.

Ron: The Ayes have it, the meeting is adjourned.
