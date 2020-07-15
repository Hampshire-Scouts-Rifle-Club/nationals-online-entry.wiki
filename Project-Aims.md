_This is the summary of the aims of the project that was sent out to the Hampshire Scouts Rifle Club management._

...

My aim in all of this is to make the scout nationals easy to enter, easy to organise and easy to run.

For the last couple of months I've been listening and observing, finding out how the nationals is run and the experience of entering and attending. Seeing what works well and where there are opportunities for improvements. I've talked to Jess Burridge, John Dohoo and Andrew Scrolin about what it takes to successfully organise and run the nationals. Doug Pepper, Alan Herbert and Jon Culshaw have told me their experience of entering teams into the nationals. I've spoken to Stephen Batchelor, Roger Monksummers, Andrew Travell and Terry Metcalf to capture their thoughts.

I see these main elements to the information architecture of the nationals:

* Entry (including camping and administration)
* Squadding
* Scoring
* Results

The entry system is where I see we have the most to gain, that is where the entrants see the biggest issues and there is the largest administrative effort. That is the main focus of the proposal I hope to have with you soon.

The results of the squadding works well. The shooters are slotted in well and they value the flexibility to change their slots where needed. The process of coming up with the squadding is a problem. John Dohoo tells me he spends twenty full days to come up with it, and the effort required forces an early deadline, and that causes stress in the entry system and organisation. I'll be proposing a way to automate this while still maintaining its flexibility.

The scoring works well. I can see some updates to make it easier for new people to come in, and to reduce the chance of entry and transcription errors. My main concern would be about resilience. The current system relies on one man and one computer, which is more risk exposure than I'd like. 

For the results the competitors would like screens with live results and leaderboards.

As a quick peek, here is what I've heard about the entry system, and from this my design goals for an online entry system.

# The Entry System

What the people who enter say:

* Getting all the information together is hard. I don't know the adult's details when I start, and then I have to get all the countersignatures and more
* The excel spreadsheet works well now that I know it, but as a new user it was baffling (every leader repeated this)
* As a user new to shooting I struggled with the terminology. I got a message that said something like 'only available with prone', and I had no idea what prone was
* The spreadsheet did a good job of stopping me doing things I wasn't allowed to do, but as a new user I was frustrated as I didn't know what the reason was
* It is great that changes can be accommodated on the day
* I like that the spreadsheet shows me the overview of what everyone is doing. I wouldn't want to lose that in an online system
* Adults struggle with camp management and shooting themselves, that makes it great that there is flexibility in when you shoot
* We enter as a group of shooters from the local scout groups. So a separate entry for each scout group is extra effort.
* The separate entries didn't capture that our different scout groups needed to camp together. I needed to know to email Jess separately to explain.
* The deadline is way too early (repeated comment)
* We didn't make the deadline this year, but fortunately we still managed to get in.
* It is a pain that I can't use my Mac for the entry
* The different competitions and trophies are confusing to new people. Yes they are in the rules, but they are hard to read
* Could there be an easier way to show RO qualifications?
* Entering by 5 July is very hard. I've got to wrangle leaders, kids, helpers, the GSL, and more
* Couldn't we do parental approval and section 21 without needing to send in a signed form?
* Can't GDPR approval just be a tick box?

Jess receives the entries. Here are a sample of the things she says:

* I only get about a quarter of the entries by the deadline, the rest come in across August
* Entries normally miss information. I have to track who has sent what and chase for the extra information and forms
* I have to make my own spreadsheet to track the status of all the entries. It is a real challenge with the manual copying and checking
* Most teams struggle with filling in the spreadsheet. I have to do it for about 10-12 teams
* Camping details are not well captured. I often have to guess what they need
* I need home and on-site emergency contacts, plus arrival time
* If they aren't camping I still need to know where they are staying and emergency contact details
* I imagine guest day forms must be on paper, but can't everything else be electronic?
* New teams are accepted by others by email, then they let me know
* The stress and pressure makes this very unpleasant
* Cheques are a nightmare
* A lot of adults seem to camp but aren't put down on the form. So we don't know if they are DBS checked, and they haven't paid
* We need to pay attention to safeguarding. We can't have all the kids details and camping details publicly available. Can it be behind a password protected site?
* There is a lot of overlap and duplication in processes, and then you get conflicts

What other people say

* Can we support late modifications? Trying to do it on the day is chaotic and time consuming
* We need to capture the missing adults
* How about a date for entries open, then closing when full, or on a specific date?
* We want to validate in the application process, the paper version stops this
* It would be good to give feedback on the cost per entry as it is being filled in

## Design goals

Based on the comments I received I worked to these design goals:

* Make an online entry system that feeds directly into the squadding and scoring system
* There should be a single point of truth for the entries. A master entry list, not different versions on different computers
* Avoid paper where possible
* Handle the leader not knowing, or having, everything when they enter
* Lead people to success and away from failure. So make it easy and obvious to do a correct entry and hard to do an incorrect one
* Help people new to the competition, and to the terminology and rules
* Capture all the camping details
* Capture all the adult details for DBS purposes
* Be GDPR compliant
