# Board Meeting Script 2026Q3

## Preamble

President: Welcome to our board meeting for the third quarter of 2026.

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
Realistically, I don't think I will be able to get this done.
At some point, we will need to get some help with accounting.
It's not mandatory from a tax perspective until we get above $50,000 in donations,
but it's bad form and may hurt our chances at some large donations.

Ron: Any questions or concerns before we move on?
(state your question or concern, if you have any)

## 2026 Budget

Ron: Can I get a motion to discuss the budget for the remainder of the year?

Alberto: Moved.

Mathew: Seconded.

Ron: We currently have $9,444 in net cash, excluding crypto.
We may have a small amount of money owing from Teespring,
I'm still pursuing that.

Our monthly income is roughly $900.
We have monthly expenses of about $3,100, and possibly $2,000 in RSoC commitments.
I would like to discuss the RSoC commitment offline as it requires some privacy.

We have enough current cash and income to last until roughly the beginning of November.

Jeremy has already committed to transfer $5,100 from past donations, when required,
and an intent to provide up to $30,000 by the end of the calendar year.
Jeremy, I would like to request the $5,100 to be donated in October or early November.
Any remaining donation can wait until the end of the year,
just in case we get a surprise donation.

Ron: Are there any questions or concerns?

Ron: If there are no concerns...

## Fundraising

Ron: Can I get a motion to discuss fundraising and RustConf?

Mathew: Moved.

Alberto: Seconded.

Ron: I want to start off by saying how genuinely excited I am about Release 0.10.
The fact that it runs on lots of off-the-shelf hardware makes a huge difference.
It runs beautifully on my 2025 Dell, which I'm hoping is the experience other people
are having.
I think once we have the release out the door, we can really push for attention.

We should make a list of places where we can get the message out.
We should ask the community for ideas on who they can put us in touch with.
We should discuss it further in the chat, but Alberto,
can you create a list of ideas of who we should contact to make sure they
are aware of the release, including possible donors, podcasts and reviewers?
We should make our own list first, then when the release is ready,
ask the community to help.

Regarding RustConf, Redox is still one of the most popular projects in the community.
I spoke with many people who were fans of Redox,
and a few who want to set me up with potential funding.

Ernest, who was my main contact at the Rust Foundation,
is no longer with the Foundation. He was at RustConf, as his final responsibility.
He made a big effort to introduce me to people, and he said hi to me every time
we were in the same room.
We have two NLnet-funded projects running right now, and a third, larger one, has just been approved.

The most important contact I made was Ankit Patel from NVIDIA,
who is responsible for Developer Relations.
Ernest introduced me and got him to engage in a discussion with me.
He didn't know anything about Redox.
I am planning to contact Ankit to ask for help getting an
RTX Spark laptop for porting/testing.
NVIDIA doesn't make the laptops, but I'm hoping he can hook me up somehow.
I will also follow up about possible funding once the release is out.

I also got to speak with Mathias Brossard from ARM.
He is part of the research group, and worked with Robin Randhawa.
He remembered me from RustConf 2024, and approached me.
He can't help us directly, but we should continue to stay in touch with him.

The Rust Foundation has a program called Rust Innovation Labs,
which provides fiscal hosting, administrative resources,
computing resources, and other services.
I want to follow up with them to see what is available if we do not use them
as a fiscal host.

There was a supply chain attack on crates.io by North Korea.
The `arrayref` crate was poisoned with a one-line change as part of
a seemingly legitimate update.
The crate was up for 90 minutes before it was removed.

There was discussion about how to catch these things before they go live,
especially given that AI submissions are now permitted on crates.io
(I think in the language as well).
One option was automated AI-based verification.
Another was to delay crate updates to allow third parties like security agencies
time to verify.
The delay would be bypassed for critical updates.
The head of the Python Foundation sat in on some of the discussion
and agreed with most of the comments.

I sat in on a few discussions about AI,
including with some people who are using it quite successfully.
It is definitely a real thing, and it is not going away.
I don't think we need to consider a change in policy right now,
but we will continue to get pressure, particularly as we pursue corporate donations.

Any questions about RustConf?

Regarding our NLnet work, the Ring Buffers project is complete,
except for a final blog post, which is due in October.
The project was in a bit of trouble, but Anhad jumped in and filled in for 4lDO2,
who was not available in the early part of the summer.
Ibuki, Anhad and 4lDO2 all did fantastic work.
Ibuki created the ring buffer mechanism,
Anhad did an async executor among other things,
and 4lDO2 did a bunch of important performance work.
Even though we did not build an io_uring front end for RedoxFS,
all the goals were met and I am very pleased with the outcome.

The Capability-based Security project has been expanded to include
Capsicum-style rights.
The new work is intended for Ibuki,
and there is a small amount of work for 4lDO2,
as well as his advice to Ibuki.
We are facing a bit of a rough spot because of the separation between
file descriptions and file descriptors.
Rights should belong strictly with file descriptors,
but schemes normally only see file descriptions.
I don't know all the details, but Ibuki and 4lDO2 are discussing it AFAIK.

The Virtualized Redox project is under way.
MJ has finished virtio-fsd, subject to bjorn3's review comments,
so now Redox in a virtual machine can use the host file system cleanly.
We are working on getting more budget allocated for MJ to make Redox
compatible with Cloud Hypervisor, which will make it possible to run Redox
as a web server in the cloud.
NLnet will be providing an extra $2,500, and we will shift $11,000 from
elsewhere in the grant.

Auronandace is working on Controlling Terminal and wasmtime support.
I need to work with him more than I have been,
I would like to get those milestones complete as soon as possible
so he can get paid.

Anhad will be working this winter on improving the network stack and virtio-net support.

I plan to work on RedoxFS improvements under this grant,
including io_uring support, more concurrency, and delayed writes.
I have been in contact with Ron Steinke regarding his RedoxFS work,
and it seems like he has laid some important groundwork without overlapping too much.

NLnet is now accepting grant applications under its new funds.
Their Restack fund runs from now until 2030.
"The goal of Restack is to build a healthy Open Internet Stack."
The next deadline is November 3.

I had an action item to ensure our donor's names are kept up to date on the website,
but I did not do that.

I had an action item to contact Vitalik Buterin.
Alberto and I looked at it.
There may be some small opportunity there because they have a "popularity contest"
as one of the ways of selecting grantees.
I plan to apply once the release is out.

Our T-Shirt sales have moved from Teespring to Amaze Commerce.
Amaze bought Teespring some time ago, and is now shutting it down.
They moved the T-Shirt designs over to our new site, but they did not move
the sweatshirts or the mugs.

Are there any concerns or questions?

## Development Activities

Ron: Can I get a motion to discuss Development Activities?

Alberto: Moved.

Jeremy: Seconded.

Ron: We continue working towards Release 0.10.
It feels to me like we are in great shape,
so in my view we should keep a very short list of permitted changes.
I'm not sure what items we feel are critical to address.

MJ's virtio-fsd work can go into a temporary fork of the redox repo if that helps,
but it would be nice to include it in the release.

Do we want to talk more about the release, or should we just update
our Tracking Issue?

## Action Items

Ron: Can I get a motion to discuss other action items?

Mathew: Moved.

Alberto: Seconded.

Ron: The following action items have been previously identified.
If anyone has anything to report on these items, please let me know.

- Website - Our website needs more content review.
Action: Ron to review, add additional links such as Careers, Governance, and such. No progress yet.
- 2024/2025 Financials - Action: Jeremy and Ron to discuss a way forward.

Are there any other action items?

## Agenda for next meeting

I would like to propose the following agenda for the next board meeting, to take place no later than December 31.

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