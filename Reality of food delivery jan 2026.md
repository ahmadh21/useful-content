# I’m a developer for a major food delivery app. The 'Priority Fee' and 'Driver Benefit Fee' go 100% to the company. The driver sees $0 of it.

I’m posting this from a library Wi-Fi on a burner laptop because I am technically under a massive NDA. I don’t care anymore. I put in my two weeks yesterday and honestly, I hope they sue me. I’ve been sitting on this for about eight months, just watching the code getting pushed to production, and I can’t sleep at night knowing I helped build this machine.

You guys always suspect the algorithms are rigged against you, but the reality is actually so much more depressing than the conspiracy theories. I’m a backend engineer. I sit in the weekly sprint planning meetings where Product Managers (PMs) discuss how to squeeze another 0.4% margin out of "human assets" (that’s literally what they call drivers in the database schemas). They talk about these people like they are resource nodes in a video game, not fathers and mothers trying to pay rent.

First off, the "Priority Delivery" is a total scam. It was pitched to us as a "psychological value add." Like I said in the title, when you pay that extra $2.99, it changes a boolean flag in the order JSON, but the dispatch logic literally ignores it. It does nothing to speed you up.

We actually ran an A/B test last year where we didn't speed up the priority orders, we just purposefully delayed non-priority orders by 5 to 10 minutes to make the Priority ones "feel" faster by comparison. Management loved the results. We generated millions in pure profit just by making the standard service worse, not by making the premium service better.

But the thing that actually makes me sick—and the main reason I’m quitting—is the "Desperation Score." We have a hidden metric for drivers that tracks how desperate they are for cash based on their acceptance behavior.

If a driver usually logs on at 10 PM and accepts every garbage $3 order instantly without hesitation, the algo tags them as "High Desperation." Once they are tagged, the system then deliberately stops showing them high-paying orders. The logic is: "Why pay this guy $15 for a run when we know he’s desperate enough to do it for $6?" We save the good tips for the "casual" drivers to hook them in and gamify their experience, while the full-timers get grinded into dust.

Then there is the "Benefit Fee." You’ve probably seen that $1.50 "Regulatory Response Fee" or "Driver Benefits Fee" that appeared on your bill after the recent labor laws passed. The wording is designed to make you feel like you're helping the worker.

In reality, that money goes straight to a corporate slush fund used to lobby against driver unions. We have a specific internal cost center for "Policy Defense," and that fee feeds directly into it. You are literally paying for the high-end lawyers that are fighting to keep your delivery guy homeless.

And regarding tips, we're essentially doing Tip Theft 2.0. We don't "steal" them legally anymore because we got sued for that. Instead, we use predictive modeling to dynamically lower the base pay.

If the algo predicts you are a "high tipper" and you’ll likely drop $10, it offers the driver a measly $2 base pay. If you tip $0, it offers them $8 base pay just to get the food moved. The result is that your generosity isn't rewarding the driver; it’s subsidizing us. You’re paying their wage so we don't have to.

I'm drunk and I'm angry. Ask me anything before this gets taken down.

[permalink](http://reddit.com/r/confession/comments/1q1mzej/im_a_developer_for_a_major_food_delivery_app_the/)
by *Trowaway_whistleblow* (↑ 23399/ ↓ 0)

## Comments

##### Post on blind and send to reporters. They use signal you can do this anonymously.  ⏤ by *RobotBaseball* (↑ 2729/ ↓ 0)
├─ That is the plan. ⏤ by *Trowaway_whistleblow* (↑ 1593/ ↓ 0)
├── I really hope this leads to change... it is truly terrible how these companies get rich while their "human assets" are scraping to get by. ⏤ by *mezzpezz* (↑ 575/ ↓ 0)
├─── I mean that’s just capitalism?! At every company it is the humans assets making the company money while the leadership skims from the top and takes it all. ⏤ by *brandonw00* (↑ 133/ ↓ 0)
├──── And that's why unions are important.  There needs to be a balance, and not take advantage of workers. ⏤ by *mezzpezz* (↑ 107/ ↓ 0)
├───── The US Govt should be the ultimate union for the citizenry. There should be laws written and enforced severely to disincentivize all the worst side-effects of unregulated capitalism. ⏤ by *Katra-of-Surak* (↑ 38/ ↓ 0)
├────── Have you looked at the US Govt. lately? You expect them to enforce laws? They are too busy breaking them. ⏤ by *NoImag1nat1on* (↑ 27/ ↓ 0)
├─────── See: "should" ⏤ by *Katra-of-Surak* (↑ 1/ ↓ 0)
├─────── deleted 
├────── deleted 
├───── deleted 
├──── No. That's unregulated capitalism. Companies will do whatever they can to increase profits and we are all aware of this. This is why heavy regulations is essential and why gutting them is bad.

Edit: Should've known better to talk about politics or economics on reddit. Yall have fun with the arguments. ⏤ by *bebopLurker* (↑ 69/ ↓ 0)
├───── No no, I was told if you regulate something that means you're against it. Thats why I'm anti-airbag and anti-seatbelt because I like cars.

\\s for the idiots that actually belief that shit ⏤ by *VanillaGorillaVilla* (↑ 22/ ↓ 0)
├───── but all capitalism will always end up unregulated, because it is so easy to buy your way in/out once you've hoarded enough capital. Which is, after all, the goal of capitalism: to be hoarding the most "capital" (resources). ⏤ by *RadioactiveHugs* (↑ 1/ ↓ 0)
├────── deleted 
├───── Unregulated capitalism is just capitalism. Untreated cancer is still cancer, even when you are treating it with everything you can it’s just mildly better cancer.

Why do you think the regulations were gut? Bc capitalists paid for them to be. It is a system where money is power and the ones with the most money have the most power, and then we expect them to allow rules that curb that power? We’d might as well bring back the monarchy in hopes the king will just not do most of the bad stuff ⏤ by *Willrkjr* (↑ 7/ ↓ 0)
├────── deleted 
├───── We tried that and then the capitalists did regulatory capture and other things to bring us to the more feudal state that we currently occupy. Capitalists will do this no matter what and the only way to permanently stop them from succeeding in this endeavor is to eliminate the concept of their being a capitalist class. ⏤ by *ThePoisonDoughnut* (↑ 8/ ↓ 0)
├────── deleted 
├───── deleted 
├──── deleted 
├─── It won't. Things only change when the lazy masses revolt. And we all know better ⏤ by *No_Investment9639* (↑ 4/ ↓ 0)
├──── deleted 
├─── deleted 
├── Consider these guys: https://www.404media.co

Smaller outlet, but they know what they're doing ⏤ by *HideTheKnife* (↑ 110/ ↓ 0)
├─── third this. 404 media is the only news outlet I am actively supporting these days. ⏤ by *Honest-Safe3665* (↑ 29/ ↓ 0)
├──── deleted 
├─── second this ⏤ by *doyouevenknowmebitch* (↑ 8/ ↓ 0)
├─── deleted 
├── You can contact Wired team via Signal [https://www.wired.com/about/wired-staff/](https://www.wired.com/about/wired-staff/) ⏤ by *Maninjau* (↑ 33/ ↓ 0)
├─── deleted 
├── Hopefully you bring evidence / screenshots too. This anti consumer behavior is disgusting. ⏤ by *_Nameless_Nomad_* (↑ 19/ ↓ 0)
├─── Need evidence to do anything. Anyone can say whatever they want. ⏤ by *selfdestructingin5* (↑ 11/ ↓ 0)
├──── Titty sprinkles ⏤ by *AvaryZig* (↑ 22/ ↓ 0)
├───── deleted 
├─── deleted 
├── If youre serious dont say you just put your two weeks in lol. If this is real youre just giving out free information about yourself. ⏤ by *noguarantee1234* (↑ 20/ ↓ 0)
├─── deleted 
├── If you’re dropping this to reporters, go for it. If the company is actually involved in illegal activities (keep in mind states have different laws around this), then NDAs are null and void. 

Illegal acts aren't confidential: An NDA cannot make a crime confidential. Agreements trying to silence reports of illegal activity, public health risks, or safety issues are generally unenforceable.

Whistleblower protection: Laws encourage reporting of illegal conduct (e.g., fraud, antitrust violations). Whistleblowers reporting to government agencies (like the SEC) are protected from retaliation, even if an NDA exists. ⏤ by *lxdengar* (↑ 13/ ↓ 0)
├─── deleted 
├── deleted 
├─ Seriously tell your story to a reporter ⏤ by *IrishwolffMutt* (↑ 27/ ↓ 0)
├── deleted 
├─ What is blind ? ⏤ by *ALostStranger* (↑ 6/ ↓ 0)
├── Mobile app that lets people post anonymously. It’s limited to people working mostly for big tech companies. Verifies your work email address so can be sure you really work for one of those companies, but your identity is private in the app. ⏤ by *Salty-Impact6620* (↑ 18/ ↓ 0)
├─── That's not anonymous and is less anonymous than reddit. ⏤ by *Few-Restaurant-318* (↑ 19/ ↓ 0)
├──── Seems like everyone forgot about GlassDoor. Employees used to be able to leave company reviews "anonymously" except if you paid GlassDoor enough, they will remove the review and deanonymize the user. ⏤ by *TheNumber42Rocks* (↑ 12/ ↓ 0)
├───── that seems like a pretty good reason to forget GlassDoor. ⏤ by *foxtrotdeltazero* (↑ 6/ ↓ 0)
├────── Yes but the lesson, we must not forget ⏤ by *TheNumber42Rocks* (↑ 1/ ↓ 0)
├─────── deleted 
├────── deleted 
├──── deleted 
├─── You realize those companies will see an email from Blind and know you've created an account right away right? ⏤ by *basement-thug* (↑ 10/ ↓ 0)
├──── deleted 
├─── Lmao. Yeah that sounds really secure and not at all an op ⏤ by *jizzyjugsjohnson* (↑ 3/ ↓ 0)
├── deleted 
├─ "I am technically under a massive NDA. I don’t care anymore. "

You didn't even tell us the company name as well as their own name. You've done neither, so you're not a whistleblower. And you definitely do care. ⏤ by *TrueJinHit* (↑ 3/ ↓ 0)
├─ deleted 
└────

##### Q1

I imagine you understand the otherside of this company for driving passengers.

Is it true that these apps will change the price based on the frequency of how you open the app and where you're located?

Example, you're in the city and location is at a busy bar, you open the app to check the current rate, gather friends for the ride, and when you order the car- the rate has actually jumped because they know you'll accept the charge at this point irrelevant of the new price.

---

Q2

I've noticed that there are major deals sometimes and I feel like I'm getting a great price- but then suddenly you get some $15 charge at the end for various thing like a "weight fee". And often I feel like those extra charges are higher on orders I have discounts on.

Are we actually saving money on those deals? Or is just a grift where they offset the cost with those final  charges.

---

And good luck. I also work in tech and I know what you're feeling right now ⏤ by *Subushie* (↑ 327/ ↓ 0)
├─ Yes to both, speacially with the advance of AI. ⏤ by *Trowaway_whistleblow* (↑ 258/ ↓ 0)
├── Can you elaborate a bit? LLMs? ML? In what way? ⏤ by *Subushie* (↑ 40/ ↓ 0)
├─── It basically allows for targeting much more personalised than before. We were not using LLMs in particular (aside from customer service). ⏤ by *Trowaway_whistleblow* (↑ 101/ ↓ 0)
├──── deleted 
├─── deleted 
├── You are amoung our our top invisible heroes! We need more heroes like you. Thank you for the info, countless of us care and feel like we're being ripped off but can't pinpoint where it's at. I'd be curious how the big w is using their algorithms. ⏤ by *tizzytazzytutu* (↑ 41/ ↓ 0)
├─── im one in the debt industry and how they calculate unfair settlement offers! ⏤ by *Fluffy_Course_9421* (↑ 3/ ↓ 0)
├──── deleted 
├── deleted 
├─ Q1:  This happened to me with Uber recently, which I don't use often.  Basic ride $23.XX.  In the amount of time it took me to ask my friend "It's 2 mins away and $23, are you ready to go?"  I tried to call it again and it was $27.XX. ⏤ by *ArtOfTheCardsNJ* (↑ 9/ ↓ 0)
├── deleted 
├─ Dynamic pricing is very real and even grocery stores have been outed doing/wanting to do it. ⏤ by *lavaniab* (↑ 3/ ↓ 0)
├── deleted 
├─ deleted 
└────

##### Power to the people brother if there was more guys like yourself maybe then these big companies be held accountable ⏤ by *Neat_Buy_8235* (↑ 1027/ ↓ 0)
├─ Nah… ghouls like this will NEVER be held accountable for their preposterously unethical behavior.  Especially since these big companies pay so much in bribes (sorry, lobby $) to our elected officials specifically so that they can continue to rig the game progressively worse.  

Selfish coward bullshit… but it will keep getting worse and worse, because it is clear that the only “citizens” whose interests are represented by our elected officials are the ultra wealthy and large corporations. ⏤ by *cityshepherd* (↑ 98/ ↓ 0)
├── They never will, until they suddenly are. Shit gets to a tipping point and then it changes fast, friend, sometime for the better, sometimes for the worse.  Reagans bullshit was pushing against milquetoast liberalism for decades, and then all of a sudden we had Trump.  Keep pushing on it, try to stay balanced and keep your focus.  Take small actions when you can. ⏤ by *drunkendaveyogadisco* (↑ 28/ ↓ 0)
├── I hate this defeatist posture. ⏤ by *funggitivitti* (↑ 3/ ↓ 0)
├─── deleted 
├── deleted 
├─ deleted 
└────

##### This sounds like a massive class action lawsuit if you do things right, with a high chance for the drivers to win this one. ⏤ by *Searching_for_Wisdom* (↑ 333/ ↓ 0)
├─ It kinda like Epstein, everyone in power is on it. So yeah, I wouldnt have my hopes set so high as you. ⏤ by *Trowaway_whistleblow* (↑ 321/ ↓ 0)
├── I’m an attorney who represents whistleblowers, and before that I did consumer fraud class actions.  If what you’re saying is true, you have a much better case than you might think.  I’m not about to doxx myself in this thread, but feel free to DM me if you’d like to talk further. ⏤ by *DeaconFrostedFlakes* (↑ 346/ ↓ 0)
├─── If somehow you both end working into this, I would like to assist with it. I am not an attorney, but I believe I can do basic organizational stuff remotely.

I would truly like to have a job again. ⏤ by *Searching_for_Wisdom* (↑ 92/ ↓ 0)
├──── I am up. ⏤ by *Trowaway_whistleblow* (↑ 72/ ↓ 0)
├───── I will throw my hat into the ring to help as well.  I do casual deliveries for 2 apps, so I can give/get real world drivers side evidence if that helps.  Dm if I can help ⏤ by *Nice-Impression3160* (↑ 52/ ↓ 0)
├────── I work FT on an app and would be down to help  ⏤ by *dino-luvr29* (↑ 18/ ↓ 0)
├─────── I make music for video games and am here to turn this ragtag team into a...musical ragtag team. ⏤ by *UpperApe* (↑ 1/ ↓ 0)
├──────── deleted 
├────── Same here. Since you've got the testimony covered though I'd be happy to supply the tacos. Homemade, of course. 

Seriously though, I hope this actually goes somewhere. It's always been painfully obvious that both of the big "services" tend to honeypot you in when you've been gone a while, and then have the gall to give you $2 for a 30m order when you're just about to cross the required AR for the next benefit tier. And I wish I was exaggerating, it's disgusting how alienated and objectified the working class is. ⏤ by *IDoLikeMyShishkebabs* (↑ 11/ ↓ 0)
├───── BE VERY CAREFUL MOVING FORWARD.

Trust no one.

I'm sorry but I would not trust anyone on Reddit blindly. ⏤ by *wrxninja* (↑ 25/ ↓ 0)
├────── THIS, TRUST NO ONE OP, BE SMART ⏤ by *MishkaZ* (↑ 1/ ↓ 0)
├────── deleted 
├───── deleted 
├─── Hell yeah for people like you. I hope you found your keys good people deserve good things.  ⏤ by *FalseBid2485* (↑ 10/ ↓ 0)
├─── I work for one of these companies as a human asset and man I would *love* to sue them and/or unionize ⏤ by *dino-luvr29* (↑ 6/ ↓ 0)
├─── deleted 
├── I am from a third world country that is fully corrupted, and even here from time to time, people win if things are done right.

But it will depend on how good are the lawyers that you find to protect yourself as a whistleblower, and to follow with the full lawsuit. This case is insane. ⏤ by *Searching_for_Wisdom* (↑ 22/ ↓ 0)
├── How many employees do you think "put their resignation in yesterday"? You might want to take this down ASAP before you're on a short list of suspects. ⏤ by *Maxamillion-X72* (↑ 7/ ↓ 0)
├─ deleted 
└────

##### I used to drive food and people, and I've, obviously, ordered food, and I had noticed this.  it's all so wrong . what can we do? ⏤ by *Ncfetcho* (↑ 134/ ↓ 0)
├─ Tip in cash ⏤ by *snippyhiker* (↑ 125/ ↓ 0)
├── That's a really great idea. The desperate drivers would probably take the ones with no tip and then you can tip them in cash when they get there. 


I have to use a delivery driver. I don't live near my parents and my mom has dementia so I send her food twice a day. 


To say I hate the delivery service is an understatement. But I don't have a lot of options  ⏤ by *TALKTOME0701* (↑ 52/ ↓ 0)
├─── If you have a driver who regularly delivers to your mum and has shown themselves to be reliable. You can always reach out to them and take it off the app. I'm a doordash driver and I've had a couple of disabled clients who reached out to me because I was the only person following the complete delivery instructions every time. We negotiated a rate that was cheaper for them than doordash and more than I was getting from doordash. They just ping me and transfer money when they need me. ⏤ by *Ded_Jesta* (↑ 85/ ↓ 0)
├──── It’s what I do in regards to my commute. I found a nice driver that lives near my place and he takes me to and from work everyday for less than I’d pay on Uber but mote than he’d earn through it. And we both enjoy the security of knowing that a) he has two rides guaranteed a workday and b) I have a driver already waiting for me when I gotta go to work or back home. ⏤ by *Tyrus1235* (↑ 35/ ↓ 0)
├───── We have a special app for this in France especially for rural areas where public transport is not that easy, it is called blablacar, it's a ride sharing that you can use for everything, and there is a forum part where you can organise your daily commute with 1 driver and with or without other passenger, it is really cheap you basically contribute to the gaz and maintenantce of the car and if the car is full it is lowest price possible. The driver is already doing this commute he is really happe to reduce commute cost with neighbours. ⏤ by *Nokam* (↑ 1/ ↓ 0)
├────── deleted 
├───── deleted 
├──── deleted 
├─── deleted 
├── If you want to receive old cold food sure.

The driver has no way of knowing you’re tipping cash. They will just see an offer at the base rate and that rate is terrible. ⏤ by *Freshmen_Parking* (↑ 15/ ↓ 0)
├─── That may be true.... Sometimes I put in the special instructions about cash tip. Or I just say please make sure you connect with me when you come to my door ⏤ by *snippyhiker* (↑ 7/ ↓ 0)
├──── The driver doesn’t see those instructions until after accepting.

All the driver knows about you and your order is where it’s from, where it’s going, and a number. 

Everything else comes after accepting or declining. ⏤ by *Freshmen_Parking* (↑ 10/ ↓ 0)
├───── deleted 
├─── deleted 
├── That is what a driver told me. For context, i live in germany and use "Lieferando" occasionally. When you finish your order there, you then have a text box that says "Would you like to tip your driver?" with some suggestions like 10%, 15% etc. I used to do that, because duh obviously. But one time one of the drivers asked me after he gave me my order, "I see here that you added a tip, is that correct?" I confirmed and he then explained "First of all, thank you for the gesture, but please dont do that. We dont get any of that, it stays with the company. If you want to tip us, use cash or dont tip at all. Dont give them more money for nothing."

It blew my mind, because i thought that would be straight up illegal and that our worker protection and transparency laws would be better than that, since the site literally says "tip the driver" rather than use some muddy, misleading wording to trick the user. Ever since its just been pay the order with paypal exactly, then give the driver some cash. Which sucks aswell, because i dont really want to give those scumbags my service, but on due to health reasons i dont get a choice on some days... ⏤ by *Comburo90* (↑ 4/ ↓ 0)
├── deleted 
├─ Uninstall the app, stop using it.

They're such massive scams anyways, who the fuck wants to pay $40+ for a $20 burger meal? ⏤ by *Medium-Pound5649* (↑ 25/ ↓ 0)
├── deleted 
├─ Not use the apps ⏤ by *Dotheywobbletoandfro* (↑ 36/ ↓ 0)
├── This will not compute for the American mind.

Going out before all the paraplegic autistic anxious  redditors come in claiming they don’t have other options.

These apps are the reason restaurants don’t have full time paid delivery drivers ⏤ by *gotnotendies* (↑ 12/ ↓ 0)
├─── I will never use these apps (and almost never eat out anyways). It boggles my mind how people not only buy overpriced small bad fast food so often but also get it delivered for a crazy amount. I think they could go to a sit down restaurant for fast food delivery prices. ⏤ by *RC_0041* (↑ 6/ ↓ 0)
├──── deleted 
├─── deleted 
├── deleted 
├─ deleted 
└────

##### I don't use food delivery services anymore, but I used to pay for those "priority fees". Out of curiosity, one day I asked a driver do they see any of that money and they told me no. Immediately stopped paying for those and about six months later, I stopped using food delivery apps all together. 

If I want to order food nowadays, I order through the restaurant native app and go pick it up. Less friction, less bullshit, no tipping. ⏤ by *FocusLeather* (↑ 122/ ↓ 0)
├─ Yeah uh, literally zero restaurants anywhere near me have their own delivery drivers let alone an APP lol. ⏤ by *Snarker* (↑ 11/ ↓ 0)
├── just call the restaurant. it’s pretty easy. some places don’t do non-doordash delivery, but most  places in the city where I live do. and you can almost always order for pickup over the phone. ⏤ by *cyclonebomb* (↑ 24/ ↓ 0)
├─── deleted 
├── deleted 
├─ deleted 
└────

##### It’s probably Uber Eats or DoorDash right? ⏤ by *MourningWood1942* (↑ 48/ ↓ 0)
├─ It’s Uber going off the terms for the fees and OPs knowledge of ride sharing (DD doesn’t taxi yet). But DD is probably set up similarly IF op is telling the truth and not just bullshitting ⏤ by *Freshmen_Parking* (↑ 52/ ↓ 0)
├── The comment about tip theft 2.0 outs it as DoorDash.   That lawsuit was very public.  There’s nothing in the post about rideshare. ⏤ by *Meatballs4all1* (↑ 14/ ↓ 0)
├─── Going to be honest I think OP is just role playing for attention. Nothing they said is news. “Fees” haven’t gone to the driver….ever. Like pizza chains have had them for over a decade and print on the box “fee is not a tip”. You can google everything in this thread right now and find information on it. Some from the companies themselves and the rest of it wild speculation from app subreddits.

Like let’s take the idea of “desperate drivers”. Is the app actually watching driver behaviors to fuck them over or is it just looking for a pattern to find someone that’s likely to take something low paying? 

OPs post really just looks like standard conspiracies about hidden algorithms taking all the blame for a job that is 70% down to dumb luck. ⏤ by *Freshmen_Parking* (↑ 15/ ↓ 0)
├──── Yeah, nothing in this post surprised me because it's all fairly well known.

It's shit and should be stopped, but none of this is new. I also think its funny that they would say they're posting on some burner only to then talk about how they just put in their two weeks yesterday...  Why even go through the attempt to anonymize yourself if you're just going to strait up out who you are? Or do people really think there are countless engineers putting in a 2 week notice every single day? 

Food Delivery apps suck, Ride Share apps suck. Something should be done. But this poster is karma farming most likely. ⏤ by *National_Equivalent9* (↑ 1/ ↓ 0)
├──── Uh, I’m not an engineer, but I can tell you there’s not a thing in this post that doesn’t make a boatload of sense based on years of working 8 different gig apps.

Each app has personality that’s a little different.  For instance the DoorDash algorithm feels like it was written by someone with the emotional intelligence of a teenager.

And the stuff about priority fees is common knowledge.  The apps won’t even neglect stacking a priority customer with a regular order.  I hear from customers all the time saying they paid the priority fee but the software still stacked their order with another. ⏤ by *Meatballs4all1* (↑ 5/ ↓ 0)
├───── deleted 
├─── He answers a question on the top comment about ridesharing as "otherside of this company". So prob not DoorDash. ⏤ by *UnifyTheVoid* (↑ 1/ ↓ 0)
├─── deleted 
├── doordash definitely doesnt give drivers any notice if yall paid "priority fee" or speedy delivery (i dont even know what it's called)

locally base pay stays the same, and even lowered last year. but maybe it's different other places ⏤ by *findingbalanceinink* (↑ 3/ ↓ 0)
├─── deleted 
├─ Probably both ⏤ by *cuusu_* (↑ 12/ ↓ 0)
├─ All of them ⏤ by *FinnegansWakeWTF* (↑ 9/ ↓ 0)
├── deleted 
├─ It’s Uber. I had heard something similar on blind about it

DoorDash and insta cart also have the same methods ⏤ by *PhaseExtra1132* (↑ 8/ ↓ 0)
├─ This sounds the most like Instacart based off of the numbers and policies described ⏤ by *nopantsjimmy* (↑ 15/ ↓ 0)
├── Yeah I've never used Door dash but Uber doesn't appear to have a priority queue, at least not in my area. Instacart absolutely does. ⏤ by *wolffangz11* (↑ 4/ ↓ 0)
├─── deleted 
├── deleted 
├─ deleted 
└────

##### Honorable thing to post but it will not be hard to track you down if someone wanted to do it. This is full of information we’d use in my line of work. ⏤ by *enjoiee* (↑ 257/ ↓ 0)
├─ There could be numerous red herrings we don't know about that he intentionally disclosed to make it sound like not himself. Such as stating "I put in my two weeks", quite possibly not. 


OP could have ran it through an AI to help with phrasing to reduce writing similarities or words/phrases he uses in e-mails frequently as well. Hell the guy could be sober and not even in a developer role and is just saying that to further push the spotlight off of himself.


At least that's what I would have done.   ⏤ by *adollopofsanity* (↑ 98/ ↓ 0)
├── > reduce writing similarities or words/phrases he uses in e-mails frequently

Stylometry is the term, in case anybody wants/needs it for further research. ⏤ by *bilegeek* (↑ 53/ ↓ 0)
├─── I've worked with anonymous surveys before, we always tell people to write in bullet points instead of sentences so that they don't sound like themselves. It works incredibly well in case anyone wanted to have a quick tip.  ⏤ by *saera-targaryen* (↑ 1/ ↓ 0)
├─── deleted 
├── deleted 
├─ Guess I gotta copypasta to keep you chasing rabbits ⏤ by *7K60FXD* (↑ 21/ ↓ 0)
├── Copypasta is the opposite of helpful. They don't want to track OP to their reddit. They'd want to track them IRL. You use the personal information and stated jargon to figure out if they work for your company, get a list of software guys, then find out who put in their two week notice within a few days of this post. Depending on how organized the company is, this could well take 15 minutes.

Then they don't ban OP's reddit. They dgaf. They have their lawyer send them a very formal letter about how disappointed they are.

Sharing the information in an "I am Spartacus!" show of solidarity would just spread the information needed to find OP ⏤ by *Serrisen* (↑ 24/ ↓ 0)
├─── This assumes OP didn't fudge key points of information specifically to make this very difficult. Maybe they quit months ago - maybe they haven't put in their 2 weeks. Maybe the details on how this all works is wrong. ⏤ by *SpaceTurtles* (↑ 15/ ↓ 0)
├──── Yeah, this. OP could have been a tech lead who quit last quarter and is posting from his BIL's Xbox while on Christmas vacation. Assuming all the 'facts' about their position are a reality is a mistake. ⏤ by *alexthealex* (↑ 5/ ↓ 0)
├──── deleted 
├─── I would make up information to hide myself better.  Like the two week notice might be fake. ⏤ by *LovelyClementine* (↑ 6/ ↓ 0)
├──── deleted 
├─── deleted 
├─ Assuming this is all true, OP should just delete this and go to media outlets. They have experience with working with anonymous sources and can use signal and other secure ways to communicate.  ⏤ by *Redwolfdc* (↑ 14/ ↓ 0)
├── > Assuming this is all true

Well there’s your problem. 

Most of the stuff is probably true and the general sentiment that these apps will try to squeeze out as much money as possible from both drivers and customers is true, but OP is 100% LARPing. 

Everything in this post is basically already known to anyone paying attention and publicly available information.  ⏤ by *Agitated_Ring3376* (↑ 5/ ↓ 0)
├─── deleted 
├── deleted 
├─ No job by Monday? Sorry man too much ⏤ by *SailDiveEat* (↑ 12/ ↓ 0)
├── Maybe I’m out of the loop but I don’t understand what that means? Is it supposed to mean, maybe a meme I haven’t seen? ⏤ by *enjoiee* (↑ 14/ ↓ 0)
├─── They're asking if you have enough info to have this person fired by Monday morning. ⏤ by *ahshitidontwannadoit* (↑ 3/ ↓ 0)
├─ What exactly is your line of work that would get this guy specifically in trouble? ⏤ by *JustAnotherWitness* (↑ 4/ ↓ 0)
├── It’s not the line, it’s the detail in the post. Op gave a specific database table name, which is likely used by one company. They also put in 2 weeks notice, gave their position in the company, and gave other likely proprietary information to a specific company. If someone within the company got ahold of this, even without tech tools, they could determine who op is easily. ⏤ by *its_all_4_lulz* (↑ 32/ ↓ 0)
├─── Yeah, OP said in a comment they want to reach out to news. But they **need** to delete this shit before they do. Unnecessary risk of being sued for what they've already admitted is covered by an NDA ⏤ by *Serrisen* (↑ 20/ ↓ 0)
├──── Yeah, they said they *want* to be sued, but that's likely the alcohol talking. ⏤ by *Xoyous* (↑ 10/ ↓ 0)
├───── That's also assuming any of this is true.  Op wants to be sued, but doesn't want to be caught and so is using a "burner laptop"?  Op is drunk and angry, but posting from the library?  Def possible, but straining the credible. ⏤ by *LongKnight115* (↑ 4/ ↓ 0)
├─── deleted 
├─ deleted 
└────

##### I take the easy way out.  I never order delivery food, ever.  Either I go out to eat or get the order to go.

I think delivery culture is designed to destroy our cultured by keeping us more and more isolated. It also adds, as this article points out, unnecessary and unwarranted fees.  Delivery services also add to the landfill problem in huge ways. ⏤ by *JimmyB264* (↑ 129/ ↓ 0)
├─ That’s definitely the outcome, but there’s no intentional design around it. Pizza delivery has existed for decades now, after all. ⏤ by *JJJ954* (↑ 40/ ↓ 0)
├── Yes, pizza delivery and take out used to be free when I was young.  Charging more for delivery and Uber Eats have driven up prices to the point many people have stopped using them and rightly so.

Take a look at what is going on with Amazon.  That whole company has been designed to provide whatever you need often on the same day and in some cases hours. This keeps us isolated from one another.  Has killed malls and ruined businesses.  All because we don’t want to leave the house. ⏤ by *JimmyB264* (↑ 17/ ↓ 0)
├─── deleted 
├── deleted 
├─ I only order delivery from places that deliver themselves. Jimmy Johns, pizza places, a limited amount of remaining Chinese restaurants. Otherwise it's eat out, takeout, or cook. ⏤ by *alexthealex* (↑ 4/ ↓ 0)
├── deleted 
├─ deleted 
└────

##### Congratulations for not being a sociopath. Late stage capitalism has set the bar incredibly low. ⏤ by *Copper-crow23* (↑ 57/ ↓ 0)
├─ deleted 
└────

##### I wish this were all big news that will make big waves. But the truth is, it probably won't.  
In fact, the "Desperation" flag you mentioned isn't even new news. I watched videos about that like a few years ago, even, and it didn't even make a splash.

The same type of algorithms are being used to determine rent prices and find out exactly how much they can squeeze out of people. And those algorithms can co-operate in order to ensure the two or more neighborhoods do not actually compete with each other on prices, instead, they will simply work together to decide how much they can get away with and get from renters, right up to the line. Instead of competing with nearby homeowners looking to fill vacancies, it instead capitalizes on the fact that people 'need somewhere to live' and knows that those people will just sacrifice other things in their lives if they have to in order to have a roof over their head. So instead of prices going down due to competition the way capitalism is supposed to function, it just creates a pseudo-monopoly.

It won't be long before these same kinds of algorithms determine how much you pay for goods inside a store. You might not pay the same for bread as someone else. Because the algorithm will have determined that you are either desperate for bread, or that you are loose with your wallet and knows that it can get away with charging you an extra 10%. Why do you think so many stores are moving towards a "scan for price" model instead of showing prices directly on the shelf?

Dumb people keep voting for deregulation or status quo, and so that is what they are going to keep getting. ⏤ by *XRuecian* (↑ 27/ ↓ 0)
├─ deleted 
└────

##### As a human I think companies that try to charge different humans different amounts for the same things should no longer be allowed to operate. ⏤ by *4D4M-ADAM* (↑ 24/ ↓ 0)
├─ Instacart was forced to stop "dynamic pricing," which charged different customers different prices for the same items at the same times at the same stores. Of course a lawsuit had to change this. *"Legislation is written in blood..."* ⏤ by *SwampTerror* (↑ 6/ ↓ 0)
├─ deleted 
└────

##### this is so dystopian holy fuck ⏤ by *Bearchiwuawa* (↑ 20/ ↓ 0)
├─ deleted 
└────

##### Will you say which app/software? Is this in the US, and is this the case for most companies in your industry? ⏤ by *Mother_Art3124* (↑ 15/ ↓ 0)
├─ It is in the USA, yes. And it is true for basically all the relevant players in the industry. ⏤ by *Trowaway_whistleblow* (↑ 29/ ↓ 0)
├── Does it begin with a D or a U? ⏤ by *Dauntless-One* (↑ 6/ ↓ 0)
├─── All of them. ⏤ by *PhaseExtra1132* (↑ 7/ ↓ 0)
├─── There’s also a G ⏤ by *slow_n_grumpy* (↑ 4/ ↓ 0)
├──── deleted 
├─── deleted 
├─ If it's in the US, it's almost certainly all of them. ⏤ by *MonCappy* (↑ 17/ ↓ 0)
└────

##### Blow the whistle, dude. Not a whole lot we can do other than encourage you to bring this information to people who will report on it and drive change forward ⏤ by *sparkeRED* (↑ 10/ ↓ 0)
├─ deleted 
└────

##### This is not a left or right issue anymore. This is everything we felt is real issue. Giving it to the media means nothing because they are apart of the problem ⏤ by *Super-Pair-4962* (↑ 10/ ↓ 0)
├─ deleted 
└────

##### Thank you for this, OP. Good luck & stay safe! ⏤ by *Flashy_Equipment8765* (↑ 7/ ↓ 0)
##### I don't know if it's the same app, but a few years ago I once forgot to do the "would you like to tip the driver" thing after ordering food, so I gave the guy money when he came. He told me that was very nice of me but that he doesn't get any of the tips that are sent through the app anyway so he wouldn't have known if I didn't tell him. I never tip from any app anymore, if one can do it they probably all do, and at least I'm sure the person gets 100% of what I want them to get. ⏤ by *Oh-Deer1933* (↑ 9/ ↓ 0)
##### Holy LARP... ⏤ by *Xaos_Xaos* (↑ 8/ ↓ 0)
├─ College freshman Chat GPT creative writing assignment.  ⏤ by *Agitated_Ring3376* (↑ 4/ ↓ 0)
├─ deleted 
└────

##### Is anyone surprised?


I avoid all those fees, plus I don't help a corporate conglomerate take advantage of their drivers by getting the things I need/want by going to the store/restaurant myself. ⏤ by *Sea-Variety3384* (↑ 23/ ↓ 0)
├─ deleted 
└────

##### Former utility industry developer. Utility companies will charge "convenience" fees at their convenience for profit until if and when a public service commission or other regulatory body complains.

Those delivery drivers who voted in the current regime (which is actively working to deregulate all over) I hope realize they've made it easier for themselves to get screwed over. ⏤ by *AccountNumber1002402* (↑ 7/ ↓ 0)
├─ deleted 
└────

##### I have so many questions… what happens to drivers who actively reject shitty offers? Are we punished (other than the low completion ratings)? Are “heat maps” actually meaningful? 

There have been times I noticed offers get higher and higher, only for it to “refresh” at a low rate. How does the app decide when to refresh. 

Appreciate your bravery. Bless you. ⏤ by *deviemelody* (↑ 6/ ↓ 0)
├─ deleted 
└────

##### You're drunk at the library? ⏤ by *Hopeandhavoc* (↑ 10/ ↓ 0)
├─ deleted 
└────

##### What I’m hearing is that we as consumers of these apps are better off not tipping through the app at all when using delivery apps? Cash or nothing is probably better overall than subsidizing the corporation, yeah? ⏤ by *Garbage_Rat_42069* (↑ 5/ ↓ 0)
├─ deleted 
└────

##### Thank you for disclosing this. I had 2 jobs that the top focused on how to  screw the clients and it wasn't for a few dollars, it was in the thousands. I made more money than I ever dreamed of and quit with no job lined up. I just couldn't live with it. I hope you're not found out and I commend you for disclosing it. ⏤ by *Babzibaum* (↑ 4/ ↓ 0)
├─ deleted 
└────

##### It's kind of weird how people rioted because Trump said the election was rigged, but society itself is rigged and no one cares. ⏤ by *Odd-Delivery1697* (↑ 6/ ↓ 0)
##### This post is suspicious.  Some of the claims make no sense...

1) Priority *does* change something in the dispatch, because if I order priority, my order comes directly to me.  If I don't, it will often times be one of multiple orders and the driver must make stops before reaching me.   It doesn't speed you up, it just makes it a "direct flight".  This seems like *you* don't know what the Priority fee does.

2) There is no "algo predicting high tippers".  This is wholly unneeded because you literally choose the tip before the order is even placed, so you could just dynamically adjust the base pay at that point without having to "predict" anything.

source: fatty mcfatpants that orders a lot of delivery ⏤ by *IceTrAiN* (↑ 11/ ↓ 0)
├─ I mean OP is making all of this up so it doesn't really matter.

In one comment they claim the algorithm is a incomprehensible neural network lol

It's all pseudo techno babble. ⏤ by *I-Have-An-Alibi* (↑ 8/ ↓ 0)
├─ Agreed, the OP is AI Generated and every comment since is vague and detail-less other than hand-wavey aLGoRiThM nonsense.

It smells like slop, and there's no detail that an actual developer would write. I'd like to be proven incorrect, but you can't trust anything posted these days - especially when the post is filled with em-dash and gptisms ⏤ by *Man_Eating_Boar* (↑ 5/ ↓ 0)
├── deleted 
├─ deleted 
└────

##### It’s kinda funny I was just writing notes for a lecture about capitalism and Karl Marx. ⏤ by *Even-Doughnut8643* (↑ 8/ ↓ 0)
├─ deleted 
└────

##### Haha...its like all the things you imagine the algorithm is doing but people would say you are crazy 🤪 ⏤ by *olsollivinginanuworl* (↑ 4/ ↓ 0)
├─ deleted 
└────

##### give drivers tips on how to game them, that will work better ⏤ by *nowaterinca* (↑ 5/ ↓ 0)
##### What would be your suggestion to drivers delivering food on the best way to maximize their income from these apps? Dos and don'ts? And I realize not using them would be it but those that truly need to. I drive doordash as a side gig to my FT job to help me with bills. ⏤ by *oldsoul2424* (↑ 5/ ↓ 0)
##### wait until people learn what we did in the debt consolidation world. ... i also rage quit - there are lots of us, they made fun of me, i went to make soap as a living . the OGs are definitely stepping away for moral reasons ⏤ by *Fluffy_Course_9421* (↑ 4/ ↓ 0)
##### It would be better if you 'fixed' the code before you left ⏤ by *RafeJiddian* (↑ 10/ ↓ 0)
├─ It would never pass. That's not how development works. Any company with a sliver of sense requires multiple developers to approve other developers work, which gets tested extensively with automated tests, and then approved for release.  
  
But ignoring that, OP isn't even making any sense because they're talking about sprint planning as if it's where they discuss and 'plan' profit and revenue tactics, but that's not what sprint planning is. They would be included in sprint planning, but sprint planning is only about planning the workload of the next sprint (usually 2 weeks long) by prioritising the work that is ready to be completed (i.e. it's already been planned and approved).  A backend engineer would rarely be included in such plans except to inform on logistics and help the product owner and designers complete the work they need to do. ⏤ by *Nagemasu* (↑ 11/ ↓ 0)
├── deleted 
├─ Adding to this if you'd like to fix the code to deposit  .0001 cent for every transaction into an account, and accidentally sent me the deets, I wouldn't have received anything I saw nothing and whatever do you mean ⏤ by *humoristhenewblack* (↑ 13/ ↓ 0)
├── lol office space. Great flick. ⏤ by *fnkymtrs* (↑ 7/ ↓ 0)
├─── deleted 
├─ deleted 
└────

##### I thought this was already a known thing. ⏤ by *Potato_cak3s* (↑ 3/ ↓ 0)
├─ deleted 
└────

##### I don’t use any delivery service. The rare occasion I go out to eat. I always bring cash for a tip. 

Everyone is complacent in this show we call life. No one wants to be inconvenienced. 


It’s amazing how people make this come to life and then have a surprising reaction.


Something about the love of money…sounds vaguely familiar. ⏤ by *imspecial-soareyou* (↑ 3/ ↓ 0)
##### I order food often but always tip the delivery guy in cash, nothing via app itself. I don’t know of better way to make sure he gets the money. ⏤ by *Reborna25* (↑ 3/ ↓ 0)
##### $0 digital tips and provide cash tips, got it ⏤ by *Level_Macaroon2533* (↑ 3/ ↓ 0)
##### I stopped using these apps a long time ago, when dude delivered my food and look sketchy as shit. I pick up my own food at restaurant and never order delivery.  Good on you for doing this. I hope it leads to change. ⏤ by *Special-Ice-5169* (↑ 3/ ↓ 0)
##### Contact a consumer protection attorney and they will help you. A surprising amount of good things can come out of civil suits and they will know the pathways to report to the appropriate regulators. Delete this thread. ⏤ by *couchesarenicetoo* (↑ 3/ ↓ 0)
##### This is the best confession I've ever seen! ⏤ by *herrytesticles* (↑ 3/ ↓ 0)
##### Post this on r/doordash ⏤ by *Odd_Secret568* (↑ 3/ ↓ 0)
##### Thanks for sharing. Its this kind of shit that is why I never use delivery apps. I'm an attorney who represents working people who dont get their wages, and using delivery apps literally funds the people trying to make it as hard as possible for me to do my job of protecting workers. ⏤ by *MTB_SF* (↑ 1/ ↓ 0)
##### i drove for uber for about 3 months, always did 12 hours straight, took every job. i made about $23 an hour after expenses. i put about 9000 miles on my car in 3 months time. ⏤ by *estebanvlobos* (↑ 3/ ↓ 0)
├─ When you say "after expenses", is that the whole thing (car depreciation & wear and tear / car insurance / gas) or is this just the upfront cost (gas) ?

At 9k miles within 3 months, that car is going to age really fast! ⏤ by *charleytony* (↑ 3/ ↓ 0)
├─ deleted 
└────

##### Parasites need a host ⏤ by *theRealPuckRock* (↑ 4/ ↓ 0)
##### Really?!?!?…if people haven’t already realized this, then holy potatoes we are cooked ⏤ by *Ok_Salary_4555* (↑ 2/ ↓ 0)
├─ deleted 
└────

##### Dude, if this is true, you just made me more cynical. ⏤ by *humble_cyrus* (↑ 2/ ↓ 0)
##### I don’t use these stupid services. Now I will continue to not use these stupid services. ⏤ by *MKD8595* (↑ 2/ ↓ 0)
##### Thank you for sharing. 

Godspeed 🤘🏻 ⏤ by *sheeckynuggees* (↑ 2/ ↓ 0)
##### Food Delivery Co.s also put their drivers at high risk of crime, especially robbery, and when one of their drivers becomes a victim they wash their hands of any responsibility to make them whole because drivers are considered contract and not employees. Usually it is the driver's car that is stolen and crashed, and their insurance will not cover damages because they were using it in their employment. ⏤ by *Ozy333* (↑ 2/ ↓ 0)
##### *removes tinfoil hat*

Wait…so I was right about everything. ⏤ by *Ok_Two_2604* (↑ 2/ ↓ 0)
##### Thx for the info. I've dealt with enough ridiculousness in business. Honest, decent people I respect. Greedy petty potentates? Not so much. Eventually, the truth comes out, and they often lose more than they thought they gained. ⏤ by *Fit-Let8175* (↑ 2/ ↓ 0)
##### I make $6/hr driving for uber eats in a city that has a minimum wage of $21.30/hr and a high cost of living.  If I could get a minimum wage job, I would, but there's just nothing out there...I have a Bachelors in Mathematics from what was a top 10 university at the time, and was leading my team in sales for the last 4 years before they eliminated our entire department.

If I dont get tips, I have to work 12 hours a day / 7 days a week, just to slightly not be able to make ends meet.  And it seems like no one tips, but this post sheds a lot of light on that.  Ive bought the official bags, dress up, etc--anything to make this livable, but the math is obvious.  It just isn't unless tips go to drivers.

I am banking on the Uber Scholarship though--i'll get myself another degree but in Business or Finance this time round ⏤ by *Free_Stomach_6767* (↑ 2/ ↓ 0)
##### One time I left an $8-$10 tip on my meal and was curious how much the driver got. When I asked him about it he looked confused, and said he didn’t get a tip like that. So I opted to start tipping in cash when I can. Then, later just decided picking up my food was faster and cheaper anyways. ⏤ by *FoamingSoap* (↑ 2/ ↓ 0)
##### Wow, thanks for sharing this OP.  I never use food delivery apps/services because I don’t think it’s worth the cost and I don’t like how the restaurants get screwed on the fees.  I had no idea that the companies were doing this much manipulation behind the scenes.  I guess I don’t have enough imagination to think up ways to screw over other people. ⏤ by *Groundbreaking_Cat_9* (↑ 2/ ↓ 0)
##### why is the company so greedy? ⏤ by *guy_rocco* (↑ 2/ ↓ 0)
##### ```
 I’m posting this from a library Wi-Fi on a burner laptop because I am technically under a massive NDA. I don’t care anymore. I put in my two weeks yesterday and honestly, I hope they sue me. I’ve been sitting on this for about eight months, just watching the code getting pushed to production, and I can’t sleep at night knowing I helped build this machine.

You guys always suspect the algorithms are rigged against you, but the reality is actually so much more depressing than the conspiracy theories. I’m a backend engineer. I sit in the weekly sprint planning meetings where Product Managers (PMs) discuss how to squeeze another 0.4% margin out of "human assets" (that’s literally what they call drivers in the database schemas). They talk about these people like they are resource nodes in a video game, not fathers and mothers trying to pay rent.

First off, the "Priority Delivery" is a total scam. It was pitched to us as a "psychological value add." Like I said in the title, when you pay that extra $2.99, it changes a boolean flag in the order JSON, but the dispatch logic literally ignores it. It does nothing to speed you up.

We actually ran an A/B test last year where we didn't speed up the priority orders, we just purposefully delayed non-priority orders by 5 to 10 minutes to make the Priority ones "feel" faster by comparison. Management loved the results. We generated millions in pure profit just by making the standard service worse, not by making the premium service better.

But the thing that actually makes me sick—and the main reason I’m quitting—is the "Desperation Score." We have a hidden metric for drivers that tracks how desperate they are for cash based on their acceptance behavior.

If a driver usually logs on at 10 PM and accepts every garbage $3 order instantly without hesitation, the algo tags them as "High Desperation." Once they are tagged, the system then deliberately stops showing them high-paying orders. The logic is: "Why pay this guy $15 for a run when we know he’s desperate enough to do it for $6?" We save the good tips for the "casual" drivers to hook them in and gamify their experience, while the full-timers get grinded into dust.

Then there is the "Benefit Fee." You’ve probably seen that $1.50 "Regulatory Response Fee" or "Driver Benefits Fee" that appeared on your bill after the recent labor laws passed. The wording is designed to make you feel like you're helping the worker.

In reality, that money goes straight to a corporate slush fund used to lobby against driver unions. We have a specific internal cost center for "Policy Defense," and that fee feeds directly into it. You are literally paying for the high-end lawyers that are fighting to keep your delivery guy homeless.

And regarding tips, we're essentially doing Tip Theft 2.0. We don't "steal" them legally anymore because we got sued for that. Instead, we use predictive modeling to dynamically lower the base pay.

If the algo predicts you are a "high tipper" and you’ll likely drop $10, it offers the driver a measly $2 base pay. If you tip $0, it offers them $8 base pay just to get the food moved. The result is that your generosity isn't rewarding the driver; it’s subsidizing us. You’re paying their wage so we don't have to.

I'm drunk and I'm angry. Ask me anything before this gets taken down. 
```


Thank you for telling this, was considering to use one of those services, but fuck this greedy shit.  ⏤ by *imwearingyourpants* (↑ 2/ ↓ 0)
##### What's the point of using "public wi-fi and a burner laptop" if you're gonna tell everyone you put your 2-weeks in yesterday? That's the most identifying information you could give. ⏤ by *delicious_toothbrush* (↑ 2/ ↓ 0)
├─ deleted 
└────

##### Thanks for reminding me to cancel my Uber One account , trying to deal as little as possible with them but it's not always possible ⏤ by *The_Kaurtz* (↑ 2/ ↓ 0)
##### The desperation score is news to me, but from experience and from testimony from other drivers I knew there had to be something like it.  Once you accept at a certain pay rate, the system "knows."  However, keeping tabs on it as a desperation value is ... a little wild, a little saddening, maybe borderline illegal, if there were such a thing as unions in the gig economy. ⏤ by *gg1ggy* (↑ 2/ ↓ 0)
├─ deleted 
└────

##### Does this mean that we can help drivers by tipping them in cash at the door with declaring on the app that we're doing so? So that the app registers is as low or no tippers, and offers drivers a higher base pay for our orders to compensate? 

I don't live in the US, but I assume the food delivery apps probably work in similar ways in other countries too. ⏤ by *scarletteapot* (↑ 2/ ↓ 0)
##### You should like leak this to AOC or Bernie or something so something can actually be done... ⏤ by *Tamajyn* (↑ 2/ ↓ 0)
##### top 10 reddit posts of all time ⏤ by *OneLongjumping5743* (↑ 2/ ↓ 0)
##### This is exactly why I've stopped using these apps. The "desperation score" and the way they pit drivers against each other is just pure, distilled evil. Thanks for having the guts to speak up before you left. ⏤ by *Ashamed_Seat6430* (↑ 2/ ↓ 0)
##### How many other people at your company have just put in their two weeks notice? You are giving away your identity with that remark and your company can and likely will sue you for divulging this information.


Or that's all a bullshit backstory. Also, you type very well for someone who is supposedly drunk. ⏤ by *thats_justice_baby* (↑ 1/ ↓ 0)
##### I've done food delivery and it now makes so much more sense why at some point after i started accepting the 3-4$ orders i started getting them way more often than higher paying ones ⏤ by *Rodditor_not_found* (↑ 1/ ↓ 0)
##### Honestly, I knew there had to be something like a desperation score for drivers, based on how these companies are also using AI for customer-end pricing. Part of the reason they want us classified as 1099s is likely so they can avoid any legal protections against pay discrimination. I’ve honestly never worked for an industry as predatory and deceptive as gig companies. 

I was going to ask how the heck you could work for such a company, until I got to the point about you quitting. Thanks for having an ethical backbone, at least.  ⏤ by *kb2926* (↑ 1/ ↓ 0)
##### This is DD for sure ⏤ by *Interesting_Listen75* (↑ 1/ ↓ 0)
##### HEY OP please delete the first seven words on  your third sentence. ⏤ by *Theb00gyman* (↑ 1/ ↓ 0)
##### This seriously calls for a regulatory audit for all of these gig economy app's source code. If casinos need to have their slot machine code regularly audited for fairness, then these should too. ⏤ by *ggtsu_00* (↑ 1/ ↓ 0)
├─ deleted 
└────

##### Instacart undoubtably engages in these business practices. They screw over both the customers and drivers to eke out every last penny they can.

There’s been multiple accounts of them already using dynamic pricing to charge customers different prices for items depending on their purchasing habits, and evidence that they are manipulating shopper pay and tips. ⏤ by *most_valuable_mango* (↑ 1/ ↓ 0)
##### Good for you for not contributing to this way of working anymore. Hope you find a decent place to work ⏤ by *drkwbr* (↑ 1/ ↓ 0)
##### This is 100% Instacart. Fuck them ⏤ by *Red-ghost1984* (↑ 1/ ↓ 0)
##### This is exactly why I hate ‘Tech’.
We’re using tech for this garbage. It’s all over the industry. Fueling capitalism in it’s absolute worst form, and I’m guttered I helped play a role in it. 
We all knew where it was headed, but very few tried to steer away. The rest of us played along, earned good money, and now Tech is among the most filthy industries. 
Happy you shared. My new years resolution is also to make the world a better place (again). ⏤ by *MindMonitor* (↑ 1/ ↓ 0)
##### > We generated millions in pure profit just by making the standard service worse, not by making the premium service better.

The definition of enshittification ⏤ by *RobutNotRobot* (↑ 1/ ↓ 0)
##### Honestly this should go to the FTC — so wrong. ⏤ by *DevelopmentOk8415* (↑ 1/ ↓ 0)
##### Used to tip but then a driver straight up told me they don‘t see nothing of that and so I stopped. ⏤ by *SpeedAdmirable6078* (↑ 1/ ↓ 0)
##### I was talking with an Uber driver the other day. He picked up a ride that was to an airport nearly 2.5 hours away. He thought he'd get a good pay out since it was such a long drive. After drop off, he made a measly $50 from the ride. He asked the rider how much they paid for the ride, they said $250. Uber took 80% of the money from the driver. Since he has to go through two tolls plus gas, he actually lost money from that drive. It's such a scam ⏤ by *resolpol* (↑ 1/ ↓ 0)
├─ deleted 
└────

##### Wow.

I've never used a food delivery app, I use Uber less than five times per year. I will now never use a delivery app and aim to never use uber.l again.

 I just switched an upcoming airport trip to a local shuttle firm. They deserve my money more. ⏤ by *championchilli* (↑ 1/ ↓ 0)
##### I’m not surprised these companies do this but it makes me extra mad because so many people treat DoorDash and Instacart as if it’s an inalienable right to be able to private burrito taxi whatever you want whenever you want and then NOT TIP. And posting these “fees” makes them even less likely to tip. It’s sick and I’m tired of people and companies not thinking about anyone else but themselves ⏤ by *orangefreshy* (↑ 1/ ↓ 0)
##### Endgame capitalism at its finest!
Unregulated and nothing is worth anything, more than dollars and dimes.

Netflix same thing, just buy FUCKING EVERYTHING.

Same thing everywhere.

Late question OP, you do put a markup on all menu items as well right?
For example i order a Burger, at the restaurant its 8 dollars, in the app its 10 and then i need to pay delivery? ⏤ by *fromsouthernswe* (↑ 1/ ↓ 0)
##### Does this apply only to your app or do you think this is an industry practice? ⏤ by *InexplicablyCharming* (↑ 1/ ↓ 0)
##### Yep, this sounds right. Sounds like Doordash to me, but the theories sounds very similar to those used by Uber/Lyft. ⏤ by *stephjackster* (↑ 1/ ↓ 0)
##### Haha smells like Grab app ⏤ by *icypeachlatte* (↑ 1/ ↓ 0)
##### deleted 
