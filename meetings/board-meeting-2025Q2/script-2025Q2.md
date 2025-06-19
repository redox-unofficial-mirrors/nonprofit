# Board Meeting Script 2025Q2

## Preamble

President: Welcome to our board meeting for the second quarter of 2025.

## Call to order

Ron: I call the meeting of the Board of Directors of Redox OS to order.

## Attendance

Ron: When I state your name please acknowledge your presence.

- Ron Williams: Present
- Jeremy Soller: Present
- Alberto Souza: Present

Ron: We have a quorum.

## Change of Directors

Ron: I would first like to note that Jacob Schneider has resigned as director,
due to personal commitments.
I would like to thank Jacob for his time as director.

## Minutes from last meeting

Ron: The minutes from the previous board meeting have been provided to you.
Are there any corrections?

Ron: If there are no corrections...

Ron: The minutes are approved as distributed.

## Financial Status

Ron: Can I get a motion to discuss our financial status?

Jeremy: Moved.

Alberto: Seconded.

Ron: The 2024 Financial Report is almost ready for review.
I will give that to you in the coming days,
and we can review and approve it.

Even though it's not formally required,
I want to establish continuity in our financial reporting.
And, once we start receiving donations over $50,000 total,
we will need to start reporting more information.

We also need to make a spot for our financials and governance documents on the website.

Ron: The 2025 First Quarter Financial Summary will also be updated
in the next few days.

There are a couple of bookkeeping notes.

First I want to note that I had been accounting for cryptocurrencies
and donations from Radworks quite incorrectly,
double counting the Radworks donations.
I have now corrected that.

The next point to be aware of is that we have accumulated funds in Donorbox
that we were not receiving into our bank account.
So previous financial reports did not include Donorbox donations.
That has been resolved,
and the donations will be going directly to the bank account in future,
and the financial reports will reflect past donations.

Our current bank balance as of June 16 is roughly $22,500,
and we have crypto assets worth around $4,500.
We have about $600 owing on our credit card.

Ron: Are there any questions about the financial status and reporting?

## Tax Status and Filing Requirements

Ron: Redox has now received it's 501(c)(4) tax status.
We are officially a nonprofit, from the US federal tax point of view.
We are not a full charity, which would be 501(c)(3),
but it won't make much difference for most of our donors.

The one major benefit is that, under some circumstances,
we can accept donations of stocks, mutual funds or cryptocurrencies,
and the donor does not have to pay tax on the capital gains.
This is not tax advice, so we want everyone to be aware of their
own tax situation.

## Trading Account

Ron: In order to enable Redox to accept donations of stock and shares,
we will need to open a trading account.
Can I get a motion that the treasurer be approved to open a trading account,
for the purpose of accepting and managing donations of shares.

Alberto: Moved.

Jeremy: Seconded.

Ron: It is moved and seconded that the treasurer be approved to open a trading account,
for the purpose of accepting and managing donations of shares.
Those in favor say Aye, those opposed say No.

Alberto: Aye.

Jeremy: Aye.

Ron: It is resolved that the treasurer is approved to open a trading account,
for the purpose of accepting and managing donations of shares.

## Report on Development

Ron: Can I get a motion to discuss Development activities and planning?

Jeremy: Moved.

Alberto: Seconded.

Ron: I want to divide the discussion into Community development work,
which is not funded, and funded work.

First, I want to thank our many contributors.
We are seeing continued growth in the number of contributors,
and we are seeing lots of progress that is reflected on our monthly reports.

Funded development is the primary focus of the Nonprofit,
so that is where I want to focus the discussion.

The current funded development activities include the following.
- We have one project funded by NLnet, that is nearing completion.
It involved a rewrite of Signals and Process Management,
with 4lDO2 as the designer and primary developer.
4lDO2's work has gone extremely well,
and our signal handling and process lifecycle
have greatly improved.
I took on the testing portion of the project,
which is also funded by NLnet,
but I have struggled with my part of the work.
4lDO2 is going to pick up some of that work part time over the next six weeks.
The funding for my portion of the work would have come to the Nonprofit,
but I want to redirect a portion of those funds to 4lDO2,
because he is picking up that work.
- We have had 4 Summer of Code projects this year,
funded from donations to the Nonprofit.
- Dynamic linking for Redox, was completed in February by Anhad.
- Ibuki is developing File Descriptor Sending for Unix Domain Sockets.
He has been making great progress.
The essential functionality has been completed and is ready for review and merging.
One of the stretch goals for his work is to separate file descriptors into
application-visible file descriptors and relibc-internal file descriptors.
That work is on hold right now because I am hoping to get funding from NLnet
that includes that work, and we can't start before the grant is verbally approved.
So Jeremy, I would like you to connect with Ibuki and make sure he is
spending time on the right priorities.
- Andrew will be working on porting SpiderMonkey and the Servo browser.
He will be starting the work in earnest in the next few days.
- Charlie is working on a Service Monitor for Redox daemons.
He has been working with me on understanding the challenges of managing daemons,
and has now started to focus on monitoring, statistics gathering and reporting
on daemon status.

We hope to build a small team of full-time developers over the next few months,
possibly up to three people, depending on the grants and donations we receive.
However, there is a lot of balancing of risks and opportunities,
so the growth of the team depends on a lot of factors.
- We have several projects proposed to NLnet.
If all of the proposals are accepted, they will fund one person full-time
for several months.
These projects are focused on containers and cloud-type functionality,
as well as performance.
- We hope to find additional grants to cover another person full-time,
but that will be a few months from now at the earliest.
This person will likely work on similar cloud-related projects.
- Jeremy has received donations toward Redox in the past that
were not available to the Nonprofit because of US Government sanctions.
That situation appears to have been cleared up,
so Jeremy has agreed to transfer a portion of those donations
over the coming months to support a developer.
However, in order to balance risk, we may not begin hiring that person
until the situation with grants and the related projects is a bit clearer.
Once we add this person, we can focus on helping Redox move toward "Alpha-ready" status,
working first on self-hosting and key performance improvements,
then stability and API completeness.

To sum up, the plan for hiring is roughly
- One developer to work on cloud-related projects starting in the next few weeks.
- A second developer for similar work, starting hopefully in two or three months.
- A third developer for self-hosting and performance, date TBD based on risk assessment.

We have been advertising that we have a position available.
We have received a small number of applications.
For privacy reasons, I don't want to talk about the current status of those applications.
However, I don't want to move forward with requesting more applications
until the grant status with NLnet becomes clearer.

Are there any questions on our current development status?

If there are no questions, we will revisit that topic when we have more clarity
with respect to the grant situation.

## Action Items

Ron: Can I get a motion to discuss other action items?

Jeremy: Moved.

Alberto: Seconded.

Ron: The following action items have been previously identified.
If anyone has anything to report on these items, please let me know.

- Coordinating Contributors - Action: Ron to try to use GitLab Projects.
- Website - Action: Ron to revive the work done by Jacob and identify a contributor to continue the work.
- Trademark - Action: Jeremy to draft a Redox trademark document based on COSMIC's.
- 2024 Financials - Action: Ron and Jeremy to complete and review.
- 2025 Development Plan - Action: Ron and Jeremy to complete and review
once feedback from NLnet is received. This is still very fluid.
We need to create a priority list and share it with the community.

Are there any other new items?

## Agenda for next meeting

I would like to propose the following agenda for the next board meeting, to take place no later than September 30.

- Approval of the minutes of this meeting
- Report on fundraising
- Report on development
- Report on action items

Ron: Is there any other business to discuss at this time?

Ron: There being no other business, can I get a motion to adjourn?

Alberto: Moved.

Jeremy: Seconded.

Ron: It is moved and seconded that we adjourn. Those in favor say Aye, those opposed say No.

Alberto: Aye.

Jeremy: Aye.

Ron: The Ayes have it, the meeting is adjourned.
