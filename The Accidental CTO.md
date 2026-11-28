![Book Cover ](images/cover.png)

# The Accidental CTO

### How I Scaled from Zero to a Million Stores on Dukaan, Without a CS Degree

*A System Design Handbook by Subhash Choudhary*

# Chapters

- [Chapter 1: The 3 AM Phone Call](#chapter-1-the-3-am-phone-call)

- [Chapter 2: The WhatsApp PDF Problem (The Origin)](#chapter-2-the-whatsapp-pdf-problem-the-origin)

- [Chapter 3: The Great Divorce: Separating the App and the Database](#chapter-3-the-great-divorce-separating-the-app-and-the-database)

- [Chapter 4: The Traffic Cop: An Introduction to Load Balancing](#chapter-4-the-traffic-cop-an-introduction-to-load-balancing)

- [Chapter 5: The Bouncer at the Database Club: Read Replicas](#chapter-5-the-bouncer-at-the-database-club-read-replicas)

- [Chapter 6: "Don't Test on Prod, Bro!": The Staging Environment](#chapter-6-dont-test-on-prod-bro-the-staging-environment)

- [Chapter 7: The Need for Speed: Caching with Redis](#chapter-7-the-need-for-speed-caching-with-redis)

- [Chapter 8: Breaking the Monolith: Our First Microservice](#chapter-8-breaking-the-monolith-our-first-microservice)

- [Chapter 9: The Unbreakable Promise: Data Consistency with Kafka](#chapter-9-the-unbreakable-promise-data-consistency-with-kafka)

- [Chapter 10: The Shipping Container Revolution: An Introduction to Docker](#chapter-10-the-shipping-container-revolution-an-introduction-to-docker)

- [Chapter 11: The Smart Clerk: Building World-Class Search](#chapter-11-the-smart-clerk-building-world-class-search)

- [Chapter 12: The Delivery Boy: CDNs for Static Assets](#chapter-12-the-delivery-boy-cdns-for-static-assets)

- [Chapter 13: The Conductor: Orchestrating Everything with Kubernetes](#chapter-13-the-conductor-orchestrating-everything-with-kubernetes)

- [Chapter 14: The Shark Tank Effect: A Trial by Fire](#chapter-14-the-shark-tank-effect-a-trial-by-fire)

- [Chapter 15: The War on Shopify: Performance as a Feature](#chapter-15-the-war-on-shopify-performance-as-a-feature)

- [Chapter 16: Our Global Brain: Designing the Dukaan Edge Network](#chapter-16-our-global-brain-designing-the-dukaan-edge-network)

- [Chapter 17: One Address, Nine Places: Owning Our Front Door](#chapter-17-one-address-nine-places-owning-our-front-door)

- [Chapter 18: The Passport Office at the Border: Custom Domains and SSL on the Fly](#chapter-18-the-passport-office-at-the-border-custom-domains-and-ssl-on-the-fly)

- [Chapter 19: The Whale: Onboarding an Enterprise Juggernaut](#chapter-19-the-whale-onboarding-an-enterprise-juggernaut)

- [Chapter 20: Escaping the Golden Cage: From AWS to Bare Metal](#chapter-20-escaping-the-golden-cage-from-aws-to-bare-metal)

- [Chapter 21: The Night Watch: Observability](#chapter-21-the-night-watch-observability)

- [Chapter 22: The Time Machine: Backups and Disaster Recovery](#chapter-22-the-time-machine-backups-and-disaster-recovery)

- [Chapter 23: The Spotlight: From Accidental CTO to Tech Leader](#chapter-23-the-spotlight-from-accidental-cto-to-tech-leader)

- [Chapter 24: The Autopilot: CI/CD for a Global Network](#chapter-24-the-autopilot-cicd-for-a-global-network)

- [Chapter 25: The Grand Finale: A Live Failover](#chapter-25-the-grand-finale-a-live-failover)

- [Chapter 26: The Accidental CTO](#chapter-26-the-accidental-cto)

## Chapter 1: The 3 AM Phone Call

### The Crash

The phone didn't just ring; it screamed.

It's a specific kind of vibration, the one that phone manufacturers design for maximum panic. A violent, angry buzz on the cheap wooden bedside table. The kind that doesn't just wake you up, but jolts you straight into a state of high alert. The time on the clock glowed a menacing red: **3:14 AM**.

My heart started pounding before my eyes were even open. At this ungodly hour, there are only two reasons for a phone call: a family emergency, or a company catastrophe. The caller ID confirmed the latter. It flashed a name I knew all too well: **"Suumit."**

Suumit Shah, my co-founder, my partner-in-crime, the business brain to my builder hands. He only calls at 3 AM for one reason. The company is on fire.

I swiped to answer, my voice a dry, croaky mess. "Hello?"

> "Subhash! Uth! Sab bandh ho gaya hai!"

Suumit's voice was a shotgun blast of adrenaline and panic through the phone speaker. *Wake up! Everything's shut down!*

He didn't need to say more. I was already out of bed, the cold floor a shock to my system. I stumbled towards my laptop, the familiar white glow of the Apple logo a beacon in the dark room. My mind was a whirlwind, a frantic checklist of digital disasters.

Did we get hacked? A DDoS attack? Some script kiddie from a foreign country deciding to take us down for fun?

Did a developer push a bad piece of code? A single misplaced semicolon that brought the whole system to its knees?

Did our cloud provider have an outage? Was this out of our hands completely?

"The site is not loading. The app is showing an error. Nothing. It's a complete blackout," Suumit continued, his voice tight with anxiety. I could hear him pacing on the other end.

"Okay, okay, I'm on it. Shanti," I said, trying to sound calmer than I felt. *Be calm.* The first rule of firefighting is to not become part of the fire.

My fingers, still clumsy with sleep, flew across the keyboard. I opened the terminal, the black screen with green text that was my window into our entire operation. This was my command center.

```
ssh root@mydukaan.io
```

I hit Enter.

The cursor blinked. And blinked. And blinked.

Normally, the login prompt would appear instantly. This delay… this was a bad sign. A very bad sign. It meant the server wasn't just sick; it was on its deathbed, struggling to even answer the door. After what felt like an eternity, the prompt finally appeared. The server was alive, but barely.

My mind raced. If the server is this slow, it's not a simple code bug. It's something deeper. Something fundamental. It feels like the machine itself is suffocating.

I typed my first diagnostic command, a simple tool to check the server's vitals.

```
htop
```

The result that filled the screen made my blood run cold. It was a sea of red.

Every single process was screaming for attention. The CPU usage bars were maxed out at 100%. The memory bar, the one that shows how much "thinking space" the server has, was completely full. The swap usage, the server's emergency overflow memory, was also full.

The server wasn't just suffocating. It was already dead and we were just witnessing the last few twitches of its nervous system.

And then I saw the reason. The simple, almost embarrassing reason for our catastrophic failure. Staring at me from the top of the system monitor was the server's total memory: **512MB**.

Five hundred and twelve megabytes.

My modern smartphone has 8 Gigabytes of RAM, sixteen times more than the machine running our entire company. Somewhere between fifty and a hundred thousand stores had been created on Dukaan by that night, their catalogs ran to millions of products, and all of it, the entire hopes and dreams of the company, was running on a machine with less power than the phone in my pocket.

There was no monitoring. No alert had fired, because we had not built any. Our alerting system was Suumit, awake at 3 AM because a seller had messaged him.

It hadn't been a sophisticated hack or a complex bug. We had simply run out of room. We had tried to host a rock concert in a telephone booth, and the telephone booth had finally collapsed.

Staring at that screen, the phone still pressed to my ear, I had a moment of terrifying clarity.

Somewhere out there, thousands of shopkeepers were asleep, trusting that their stores would be open when they woke up. A sari seller in Surat. A home baker in Indore. People who had never heard the word "server" and should never have to. Their livelihoods were running on a machine with less memory than the phone in my hand, and the person responsible for that machine was me.

How on earth did I, a guy with no computer science degree, no formal training in scaling systems, end up responsible for this?

"Subhash? Kuch bol!" *Say something.*

"Ek minute." And in that minute, with the cursor blinking at me, I was not in that dark room at all. I was seventeen, and it was almost 3 AM, and a server was down. It was just not mine.

### The Night Shift

**Virar station. March 2008, 5:10 PM.**

The platform is already full and the train has not come. When it comes, I do not board it. A wave of shoulders lifts me off my feet and sets me down inside, somewhere near a pole I cannot reach. An elbow finds my ribs. Someone's breath settles on my neck. My feet touch the floor when the crowd decides they should.

My phone buzzes against my thigh. I work my hand down to it one centimetre at a time.

"Haan, Maa."

"Khana khaya?" *Have you eaten?*

"Office mein khaunga." *At the office.*

"Itni shaam ko office?" *Office, this late?*

"Raat ka kaam hai, Maa. America ka time." *It's night work. America's time.*

A pause on the line. She has never seen a computer. She has stitched blouses for ten rupees apiece for sixteen years so that I would become a graduate, and I am on a train going the wrong way at the wrong hour to do a job she cannot picture, because graduation cost money we did not have.

"Theek hai. Dhyan rakhna." *Okay. Take care.*

The man pressed against my back has been listening. He does not care. Nobody in this compartment cares where I am from, and that is the first thing the city gave me, and it was a kindness. The local does not check your degree at the door. It only checks whether you can hold on.

**Zenith Infotech, Andheri. Night one.**

A hall the size of a cinema, lit only by monitors. Rows of people in headsets, each face blue. At the front, a man with a lanyard is briefing six of us, the new trainees, and he is not slowing down for anyone.

"Fifteen thousand MSPs in America. Each one has ten, fifteen clients. Each client has a rack: mail server, file server, web server, domain controller. Fifteen lakh machines. You will not remember that number. You will remember this: any one of them coughs, a light goes red on your screen and a chat opens. Your job is to make the light go green."

He points at a seat. "Trainee. Sit."

I am seventeen. My joining paperwork is sitting in a drawer until my birthday. I have a six-month certificate in hardware and networking that an uncle paid for and a mark sheet that says commerce. I sit.

The light goes red at 2:40 AM. A chat window opens.

> **Client:** Exchange is down. Nobody in the office can get mail. Fix it.

I type the first line of the script. *Hi, this is Subhash from Zenith Support, I understand your Exchange server is unreachable, I will be assisting you tonight.* My hands are shaking. Across the desk, two engineers are arguing in a language I recognise as English and cannot follow. *Store dismounted. Failover. Domain controller.*

The one nearest me notices me staring. "Kya padha hai tune?" *What did you study?*

"Commerce."

"Cool." He turns back to his screen.

Nobody here is going to help me. Nobody here is going to stop me either. Somewhere around three in the morning, with the light still red, I understand the only rule this room has.

Learn, or become irrelevant.

**Same desk. July 2008.**

Another Exchange server, because it is always an Exchange server. The script says reboot, confirm, close the ticket. My finger is on the key.

I do not press it. I open the Event Viewer instead.

"Reboot maar na. Kyun padh raha hai?" The senior at the next desk, not looking up. *Just reboot it. Why are you reading?*

"Ek minute."

Thousands of grey lines. I scroll down to the time the light went red and start walking backwards. A warning. Another warning. A disk at ninety-nine percent. Then the line, three seconds before everything stopped: the mail store taking itself offline because it had nowhere left to write.

Something in my chest goes quiet. The server did not mysteriously die. It told someone, in order, exactly what was happening to it. Nobody was listening.

I clear the disk and remount the store. The light goes green without a reboot.

"Kaise pata chala?" *How did you know?*

"Log mein likha tha." *It was written in the log.*

From that night I read the log on every ticket before I close it. Then I start wondering about the thing on the other side of the log: the software that wrote those lines, and the agent we install that reads them off a machine in Texas and posts them as XML to a database in Mumbai, in real time. I ride the 3 AM train home thinking about nothing else. At a second-hand computer on a dining table in Virar, I start pulling it apart. WordPress, because I can see it. PHP, because it is underneath. MySQL, because that is where the data lives. One broken thing a night.

**The manager's cabin. 2010.**

He has a salary sheet open. He does not look up when I knock.

"Bhaiya, intranet main bana doon?" *Can I build the intranet?*

Now he looks up. "Tu hardware wala hai na?" *You're the hardware guy, no?*

"PHP seekh liya." *I learned PHP.*

He looks at the sheet, at my name, at the number next to it, which is eight thousand rupees a month. He looks back at me.

"Bana." *Build it.*

The company portal. Then a partner portal for the fifteen thousand customers. Then a CRM, from scratch, that a television company ends up buying. My salary triples in a year. Four years later the trainee who was afraid to be asked a question is leading technology for the cloud services business, with forty people reporting to him.

**A conference room. Early 2013.**

A sheet of paper on the table. Forty names. The boss slides it across.

"Recession hai. Business mein loss hai. In sabko jaana hoga." *There's a recession. The business is losing money. All of them have to go.*

"Ye meri team hai." *This is my team.*

"Isliye tum bataoge." *Which is why you'll tell them.*

I know every name on the sheet. Most of us joined together. I call them into the room in fours and fives and say the sentence, and by the second group I know I will have to say it eight more times. A man I hired myself nods, says "Theek hai, sir," and does not get up from his chair for a long time. Someone says the words home loan. Someone says school fees. They are support engineers on a system that exists only inside this building, and they know what that is worth outside it.

Five years I have spent making myself indispensable. Indispensable, it turns out, is not a word a spreadsheet understands.

**Virar local. That evening.**

Same elbows. Same breath on the neck. One line, over and over.

*Kya point hi sala job ka?* What is the damn point of a job?

*Khud ka kuch karenge.* I will build something of my own.

It is not a movie. I cannot walk in tomorrow and quit; there is a house on EMI and people who eat because of that salary. So I go home, sit at the dining table where I learned PHP, and open a blank page.

How that blank page became Dukaan is a story for the end of this book. What mattered at 3:14 that morning was simpler. I had spent five years in a dark room watching other people's servers die in the middle of the night, and reading, afterwards, the story of why. Now the server was mine. The shopkeepers asleep out there had not been handed a list. Nobody was going to decide their lives from a boardroom while they slept, because the person responsible for their machine was me, and I had promised myself a long time ago which side of that sheet of paper I would be on.

"Subhash!"

"Haan. Main hoon." *I'm here.* The cursor was still blinking. The light was red. I knew what to do with a red light.

I opened the logs.

To understand what I was up against, you first need to understand the beast we were trying to tame. You need to understand the anatomy of the very thing that was currently on fire: our server.

### The Single Chef Kitchen

"Kya dikh raha hai?" Suumit, still pacing. *What are you seeing?*

I was looking at htop, the screen that shows you, live, what a server is doing to itself. Red bars. Full bars. A list of processes fighting each other for the top of the screen.

"Kitchen bhar gaya hai." *The kitchen is full.*

"Kya?"

Suumit is not an engineer, and at 3:20 in the morning I was not going to teach him operating systems. So I told him what I will tell you, because it is the most useful thing I know about infrastructure and everything else in this book is built on it. Forget blinking lights in a cold data center. A **server** is a restaurant kitchen with a single, very busy chef.

"Think of the server as a kitchen. There's one chef. That's the **CPU**. He reads the recipe, that's our code, takes ingredients, that's our data, and makes the dish. A web page. An order. A search result. A faster chef is a faster CPU. A chef with four arms is a four-core CPU; he can chop and stir and fry at the same time."

"Hamara chef kaisa hai?" *What's our chef like?*

"One arm. One core. And right now he's cooking for ten thousand people."

"Toh aur chef lao." *So get more chefs.*

"Chef is not the problem tonight. Look at the countertop."

The countertop is **RAM**. It is the chef's working space, where he keeps everything he is cooking with right now: the pans on the flame, the vegetables half-chopped, the salt within reach. Grabbing something from the countertop takes no thought at all. More RAM is a bigger counter, and a chef with a big counter can run many orders at once because everything is already in front of him.

"Our countertop is 512 megabytes. That's a cutting board. And on that cutting board we have the app, the database and the operating system, all elbowing each other for space."

"Aur jab jagah khatam ho jaaye?" *And when the space runs out?*

"Then he goes to the pantry."

The pantry is the **disk**. It holds everything long-term, the recipe book, every ingredient, the appliances, and it is enormous compared to the counter. It is also slow. You do not want your chef walking to the back of the restaurant every time he needs a pinch of salt. When the counter overflows, the server starts using a slice of the pantry as emergency counter space. That slice is called **swap**, and when I say the swap bar on my screen was full, I mean the chef had stopped cooking and was now spending his night running to the pantry and back with one onion at a time.

"Aur ye sab ek hi banda kar raha hai?" *And one guy is doing all of this?*

"That's the actual problem."

Because in our kitchen the one-armed chef was not just cooking. He was running the **app**, reading the recipe and making dishes. He was managing the **database**, which is the pantry itself, organising and fetching and storing every ingredient. And he was the **waiter**, running to the front of the restaurant to take orders from thousands of customers at once. Every one of those jobs wanted his attention at the same instant. The app wanted CPU time. The database wanted to write to the disk. Every incoming visitor wanted a little piece of the counter. They were all fighting over the same scraps, and the result was gridlock. Engineers call this **resource contention**. Suumit called it something I will not print.

![Figure 1.1: The anatomy of a server as a kitchen: the CPU is the chef, RAM the countertop, the disk the pantry, and the network the waiter at the front. On the first Droplet one chef did all four jobs at once.](figures/fig-1-1.svg)


"Toh ab?" *So now what?*

"Ab main padhta hoon ki kaun kya kha raha hai." *Now I read who is eating what.*

That is what htop is for. It is the CCTV camera in the kitchen, and once you know the kitchen, the screen stops looking complicated. You look at four things:

- **The CPU bars at the top.** All red, all at 100 percent: the chef is overworked.
- **The Mem bar.** Full: the counter is overflowing.
- **The Swp bar.** Filling: the chef is using the pantry as a counter, and you are in trouble.
- **The process list.** Who is eating what, sorted by appetite. This is where the culprit lives.
- **Load average**, the three numbers top right: how many processes are waiting for the chef, averaged over 1, 5 and 15 minutes. On a one-core machine anything above 1 is a queue, and ours read 14.
- **The `wa` figure** in the CPU line, I/O wait: the share of time the chef spends standing at the pantry door with nothing to do. High `wa` with a full memory bar means the machine is not slow because of your code. It is slow because it is swapping.

Learning to read that screen is the first step to becoming a CTO, accidental or otherwise. It is how you stop guessing and start diagnosing. That night the screen was saying one thing in four different ways: the kitchen was fundamentally, fatally too small for what we had asked of it.

"Bada server le lete hain," Suumit said. *Let's just take a bigger server.*

"Haan. Aaj raat ke liye." *Yes. For tonight.* "But the kitchen isn't the real problem. The recipe book is."

### Our Glorious, Dangerous Monolith

The server was the kitchen. The recipe book the chef was cooking from is what engineers call the **architecture**, and ours was the one almost every startup begins with.

We had a **Monolith**.

The name sounds like an ancient stone slab. The idea is simpler than the name. A monolithic application is one where all your code lives in a single, unified block. Our code for signups, product catalogs, orders, seller dashboards, payments, everything, was one Django project. One massive, all-in-one cookbook, with the appetizers, the mains, the desserts and the drinks bound into a single volume.

#### Why We Started with a Monolith (And Why It Was the Right Choice)

I want to be very clear about this: starting with a monolith is not a mistake. For a startup it is usually the **best possible choice**. In the early days your only goal is to ship fast enough to find out whether anyone wants the thing at all, and the monolith is built for speed:

- **Simple to develop.** Everything is in one place. You write a function and call it. No services talking to each other over a network.
- **Simple to test.** The whole application runs on your laptop.
- **Simple to deploy.** One block of code, one server. Done.

Our monolith is what let two people build and launch a working e-commerce platform in 48 hours. Had we started with "microservices" (we will get there, much later), we would probably still be debating the design.

The monolith was our superpower. Like every superpower, it had a side effect.

#### The Hidden Dangers of the Monolith

As the cookbook grew, the problems appeared:

- **It became heavy.** Finding one recipe took longer. Knowing whether a change to the desserts would break the appetizers became nearly impossible. Engineers call this **tight coupling**.
- **One mistake could ruin the whole book.** A typo in a minor recipe can make the whole volume unreadable; a bug in a minor feature can take down the whole site.
- **You cannot hire a specialist.** A pastry chef still has to learn the entire book before he can touch a page.

And the one that killed us that night: **you cannot scale one part of the book without scaling the whole thing.**

Our storefronts were getting thousands of visitors; the main course was wildly popular. The seller dashboard, the appetizers, was barely used. But they lived in the same monolith on the same server, so the demand for the main course starved everything else of resources, and the whole kitchen went down together.

A single point of failure in software, running on a single point of failure in hardware. It was a time bomb, and at 3:14 AM on a Tuesday, it had finally gone off.

### 4:50 AM

Understanding why a machine is dying does not bring it back. Sellers were still staring at errors, and the first of them would start opening their shops in two hours. I needed the mechanism, not the metaphor, and the mechanism was in the logs.

```
dmesg | tail -50
```

The kernel keeps its own diary, and on a server that has run out of memory the last pages all say the same thing:

    Out of memory: Kill process 2731 (gunicorn) score 212 or sacrifice child
    Killed process 2731 (gunicorn) total-vm:412380kB, anon-rss:148204kB
    Out of memory: Kill process 2748 (gunicorn) score 209 or sacrifice child

Line after line, going back hours. This is the **OOM killer**, the Linux kernel's last resort. When every byte of RAM and swap is spoken for and a process asks for more, the kernel does not politely refuse. It picks the process it judges most expendable, usually the one using the most memory, and kills it outright so the machine itself survives. Each line was a Gunicorn worker, 140-odd megabytes of it, being shot in the head. Gunicorn's manager process would dutifully start a replacement, the replacement would load Django, fill its share of the counter, push the machine back over the edge, and the kernel would shoot that one too. For hours our application had been dying and respawning several times a minute, serving a handful of requests between executions. The red bars in htop were the symptom. This was the cause.

The arithmetic was embarrassing once I saw it. We were running four Gunicorn workers, because that is what the tutorial said. A Django worker with our codebase loaded sat at roughly 120 to 150 megabytes. Four of them was 500 to 600 megabytes. PostgreSQL wanted a hundred or so for itself and its cache, the operating system another sixty, Nginx a little more. We had been asking for about 800 megabytes from a machine that had 512, every second of every day, and for weeks the swap had quietly absorbed the difference. Then fifty thousand stores became a hundred thousand, the swap filled, and the kernel started killing things.

![Figure 1.2: Everything on the first 512 MB Droplet: Nginx, four Gunicorn workers of about 140 MB each, Django and PostgreSQL. The machine needed about 800 MB, and the kernel's OOM killer kept shooting the largest worker.](figures/fig-1-2.svg)


"Suumit. Samajh gaya." *I understand it.*

"Toh theek kar." *So fix it.*

There were two fixes. The right one, separating the database from the application and rethinking the worker count, would take a day I did not have at five in the morning. The fast one would take six minutes.

I logged into DigitalOcean, powered the Droplet off, and chose the plan with 4 gigabytes of RAM and two CPUs. Eight times the memory. Forty dollars a month instead of five. The same server, the same disk, the same IP address, just moved onto a bigger slice of a bigger physical machine. This is **vertical scaling**, and it is exactly what Chapter 4 will spend several pages explaining is not a strategy. At 4:50 AM it was not a strategy. It was a tourniquet.

Power on. SSH, and this time the prompt came back instantly. `htop`: memory bar at a third, swap at zero, load average falling through 3, 2, 1. The Gunicorn workers sat quietly at the top of the process list, no longer being executed. I refreshed a store page. It loaded in under a second.

"Chalu ho gaya," I said. *It is working.*

Silence on the line, then a long exhale. "Kitni der tak?" *For how long?*

That was the right question, and I did not have a number for it. The bigger machine bought us headroom, not a solution. The same four workers, the same database, the same monolith were now competing for a bigger counter, and at the rate stores were being created, the counter would fill again. Weeks, I guessed. Maybe less.

Total outage, from Suumit's phone call to the first store loading: about two hours. The first sellers opened their shops at seven and never knew.

I did not go back to sleep. I sat with the dmesg output and the htop screen and a notebook, and by the time the sun came up I had written down the sentence that became Chapter 3: *the database and the application cannot live in the same room any more.*

## Chapter 1: Key Takeaways

- **Read the logs before you reboot. The reboot destroys the only evidence of what went wrong.**
- **When RAM is exhausted the OS swaps to disk, and disk is roughly a thousand times slower than memory. A server in heavy swap is not slow, it is effectively down.**
- **Running the app, the database and the web server on one machine means they compete for the same CPU, RAM and disk I/O. The first scaling move is always to separate them.**
- **A monolith is the correct architecture for a team of two. It becomes the wrong one when you need to scale one part of it independently of the rest.**
- **htop tells you five things that matter: CPU per core, memory, swap, load average, and which process is eating them. Learn to read it before you learn anything else.**
- **When RAM and swap are both full, the kernel's OOM killer shoots your biggest process. dmesg shows it. A service that keeps dying and respawning is being executed, not crashing.**
- **Size Gunicorn workers to memory, not to a tutorial. A Django worker is 120 to 150 MB; four of them plus Postgres does not fit in 512 MB, and swap only hides that for a while.**
- **Vertical scaling is a legitimate emergency move. Resize, restore service, then fix the architecture while the headroom lasts.**
- **Every architecture has a ceiling. Know roughly where yours is before you hit it, because you will hit it at 3 AM.**

## Chapter 2: The WhatsApp PDF Problem (The Origin)

### The Idea and the Skateboard

Every startup story begins with a problem. Ours began with a grainy PDF and the chaos of a nationwide lockdown.

The year was 2020. The world had pressed a giant pause button. In India, streets that were once a chaotic symphony of horns, hawkers, and humanity fell silent. The familiar rhythm of daily life was broken. For millions of small business owners - the kirana store uncle, the neighborhood vegetable vendor, the lady selling homemade sarees - it was a catastrophe. Their shutters were down, their customers were locked in, and their livelihoods were evaporating.

The only lifeline was the internet, specifically, WhatsApp. It became the new marketplace, the new storefront, the new bargaining counter. But it was a messy, inefficient, and deeply frustrating one.

This is where my co-founder, Suumit, enters the picture. He comes from a shopkeeper family; his uncle ran a shop, and he had built his very first website, years before any of this, for a shopkeeper in his village. So when the shutters came down, he was not reading about the pain in a newspaper. He was getting it on WhatsApp.

The message that lit the fuse did not come from a kirana store. It came from Jockey. The innerwear brand, a company with factories and a listed parent, had put out a notice to its customers that it was not accepting orders online during the lockdown; if you wanted something, you messaged them on WhatsApp. Suumit read it and said the sentence that became the company.

"If a company like Jockey cannot manage orders on WhatsApp, what is going to happen to the small shopkeeper?"

Because we both knew exactly what was going to happen. We were watching it happen in every grocery store and sweet shop around us.

The process was a masterclass in inefficiency.

**Step 1: The Catalog.** The shopkeeper would send every potential customer a multi-page PDF document. It was a terribly formatted, low-resolution file, likely made in Microsoft Word and saved incorrectly. Product names were misaligned, prices were blurry, and it was impossible to search. To find out if they had your favorite brand of biscuits, you had to manually scroll through five pages of grainy images.

**Step 2: The Order.** The customer, after much squinting and zooming, would then have to type out their entire order in a long, error-prone text message. "Ek packet Maggi, do kilo atta, aadha kilo cheeni, woh blue wala Lays ka packet..." (*One packet of Maggi, two kilos of flour, half a kilo of sugar, that blue Lays packet...*)

**Step 3: The Confirmation.** The shopkeeper, now juggling dozens of such chats, would have to manually confirm each item. "Sorry madam, blue Lays is out of stock, we have green." This would trigger another round of back-and-forth messages.

**Step 4: The Payment.** Finally, after the order was confirmed, the shopkeeper would send his UPI ID or a QR code. The customer would pay using GPay or PhonePe and then - the most crucial step - send a screenshot of the successful transaction as proof. The shopkeeper's phone gallery was a graveyard of thousands of payment screenshots, with no easy way to reconcile who had paid for what.

![Figure 2.1: Selling on WhatsApp before Dukaan: a blurry PDF catalog out, a typed order back, a round of confirmations, then a UPI payment and a screenshot as proof.](figures/fig-2-1.svg)


It was a nightmare. A digital jugaad (a makeshift hack) born out of desperation. And the big marketplaces, the grocery startups with billion-dollar budgets, were the only ones who could do anything about it, and they were doing it for themselves.

One evening, my phone rang. It was Suumit. I could hear the energy crackling through the receiver. He wasn't just talking; he was practically vibrating with an idea.

"Subhash, yaar, this is crazy," he began, launching straight in without a hello. "If the customer can't go to the shop, and the shop can't go to the customer, then the shop has to go to the customer's phone. We have to do something."

He had already been doing something. For days he had been walking into the restaurants and shops that were still half-open around his house and asking the owners the same question: if I could get you orders online, what would it have to look like? The answers were all the same. Simple. No app to download for the customer. No computer. Something I can set up myself, from my phone, today.

"We need to build something simple for these guys," he said, his voice getting more intense. "Ek app, jahan pe woh log apna saaman list kar sakein, aur customers seedha order kar dein. Simple. No PDFs, no long chats. Just a link. They get their own online dukaan." (*One app, where they can list their products, and customers can order directly. Simple... their own online shop.*)

The word hung in the air: **Dukaan**. Shop.

He was right. The problem wasn't a lack of technology; it was a lack of simplicity. These sellers didn't need a complex platform like Amazon or Shopify. They didn't have the time or the technical skills for that. They needed something as easy to use as WhatsApp itself, but designed for commerce.

That phone call was the spark. But an idea is just a thought. To turn it into something real, you have to build. And in the startup world, you have to build *fast*. We didn't have the luxury of spending six months creating a perfect product. We needed to know, within days, if this was an idea worth pursuing.

This brings us to one of the most important concepts for any aspiring founder or techie: the **MVP**.

#### An Experiment with a User Interface

"Payments bhi chahiye," Suumit said. "Delivery tracking. Customer login. Themes." *We need payments too.*

"Nahi chahiye." *We don't.*

"Kaise nahi chahiye?"

"Because we don't know yet whether anyone wants a store. We're not building a product this weekend. We're building an experiment."

The term MVP, Minimum Viable Product, gets thrown around as if it means a smaller, buggier version of the final thing. It does not. An MVP is a scientific instrument. Its job is not to make money or attract users; its job is to test your single most important hypothesis with the least possible effort. Ours was: *if we give a small business owner a dead-simple way to create an online store, will they use it?*

The picture I gave Suumit is the one I still use. If the problem is "transportation," you do not start by building a car. A car has an engine, a chassis, electronics, seats; by the time you finish, you may discover the customer wanted a motorcycle. You build a **skateboard** first. It is crude, but it moves a person from A to B, and it answers the real question: do people want to move on wheels at all? Then a scooter, then a bicycle, then the car, learning at every step.

So we threw out everything and defined the skateboard. We called it **Dukaan's core loop**:

- **Create a store.** Phone number, OTP, store name. Live. No email, no password, no forms.
- **Add products.** Name, price, one photo from the phone gallery. No categories, no sizes, no colours, no inventory.
- **Share a link.** mydukaan.io/mystore, pasted straight into WhatsApp.

That was it. Not a platform, not an e-commerce suite. A tool to replace an ugly PDF with a clean, mobile-friendly page. We gave ourselves one weekend to build and launch it.

**The 48-hour hackathon was on.** First decision: what do we build it with?

### Choosing Our Tools

In software your set of tools is your **tech stack**, and the first rule of choosing one for a weekend is that there is only one rule: speed. Not the most scalable stack, not the most fashionable one. The one that gets you from zero to working in the fewest hours, which almost always means the one you already know.

#### Python and Django, in a Weekend

We chose **Python**, because it reads almost like English and gets out of your way; when you are racing the clock, you do not want to fight your own tools over a missing semicolon. And we chose **Django**, Python's "batteries-included" web framework, which is the difference between felling your own trees and buying a prefabricated house kit. Two of those batteries alone justified the choice:

- **The Django admin panel.** With a few lines of configuration, Django generates a complete, secure back-office where we could see every store and product the moment it was created, and fix anything that broke. Building that by hand is a day's work. Django gave it to us in fifteen minutes, and it became our mission control for the launch.
- **The ORM.** Instead of writing raw SQL (`SELECT * FROM products WHERE store_id = 123;`), we wrote Python (`Product.objects.filter(store_id=123)`). Easier to read, faster to write, and immune to a whole class of security holes called SQL injection.

Could we have used Node.js, or Ruby on Rails? Yes. Rails in particular would have been fine. But in a speedrun you bet on the tools in your hands, and mine were Python and Django.

#### Why a Relational Database, and Why Postgres

Everything the app knew, stores, products, prices, orders, had to live somewhere permanent. That is the **database**, and if the framework is the house kit, the database is the foundation.

We chose a **relational database**: data in tables, like very powerful spreadsheets, with rules connecting them. A `products` table, a `stores` table, and a rule that every product must belong to a store. E-commerce is nothing but relationships and rules, products to stores, orders to customers, and you want a foundation that refuses to let an order float around without a customer attached. A relational database enforces that for you.

Among relational databases we chose **PostgreSQL**. MySQL would have served the MVP just as well; Postgres had a reputation for being the more rigorous of the two, and I knew it had advanced features we would not need that weekend but might need later. One of them, **LISTEN/NOTIFY**, became the secret weapon behind our real-time caching system in Chapter 7. Choosing a foundation stronger than today's house is one of the few kinds of over-engineering I will defend.

Python, Django, PostgreSQL. Now we needed a place to put it.

### Pouring the Foundation

A server is the plot of land. We did not need AWS or Google Cloud; that is buying an industrial park to build a single house. We went to **DigitalOcean**, which had made getting a server about as hard as ordering a pizza, and in under five minutes we owned the machine that would later cause all the drama in Chapter 1: an Ubuntu Linux **Droplet** with **512MB of RAM, one virtual CPU and 20GB of disk**, in their **Bangalore** data center so it would be close to our first users, for **five dollars a month**. For a project with zero users and zero revenue, it felt like the responsible choice. It was a tiny plot, but it was ours.

We got in the only way you get into a server, over **SSH**, an encrypted key to a windowless building you will never see: `ssh root@<ip>`, and then a black screen with a blinking cursor, which for the next few years would be where I lived.

#### Nginx and Gunicorn: the Waiter and the Kitchen Manager

You cannot point the internet directly at a Django application. Django is the head chef and the recipe book; it is not built to have ten thousand hungry people running into the kitchen shouting orders. You need two more people, and they are the same two in almost every Python deployment in the world.

- **Nginx, the waiter.** The first thing every visitor meets. It is very good at handling thousands of connections at once and doing simple things fast. If a visitor wants an image or a stylesheet, Nginx fetches it from the pantry (the disk) and hands it over without bothering the chef. If the request needs real cooking, a store page, say, Nginx walks it to the kitchen door.
- **Gunicorn, the kitchen manager.** It takes the order from the waiter, translates it into something the chef understands, and runs several line cooks (worker processes) so more than one order can be cooked at once.

Visitor to Nginx; Nginx to Gunicorn; Gunicorn to Django; and the finished page back along the same path. Two configuration files tell them how to talk to each other. We installed both, pointed a domain, mydukaan.io, at our new IP address, and, with trembling fingers, typed the address into a browser.

![Figure 2.2: One request through the monolith: shopper to Nginx, to a Gunicorn worker, to the Django view, to Postgres, and the page back the same way. Every row carries a store_id, so the view only ever shows one shop's products.](figures/fig-2-2.svg)


A "Hello, World" page, served from a five-dollar server, at eleven on Saturday morning.

The foundation was poured. Now we had to build the shop on it, in the thirty-six hours that were left.

### Saturday, Sunday

**Saturday, 11 AM.** The hello-world page is up. The server has a name, mydukaan.io, and nothing else. Suumit has already messaged four times. I open a blank `models.py`, because everything in a Django project starts with the question: what are the nouns?

There were three.

```
class Store(models.Model):
    name   = models.CharField(max_length=100)
    slug   = models.SlugField(unique=True)      # mydukaan.io/<slug>
    phone  = models.CharField(max_length=15)    # the owner's login
    created = models.DateTimeField(auto_now_add=True)

class Product(models.Model):
    store  = models.ForeignKey(Store, on_delete=models.CASCADE)
    name   = models.CharField(max_length=200)
    price  = models.DecimalField(max_digits=10, decimal_places=2)
    image  = models.ImageField(upload_to='products/')

class Order(models.Model):
    store    = models.ForeignKey(Store, on_delete=models.CASCADE)
    customer_phone = models.CharField(max_length=15)
    items    = models.JSONField()               # [{product_id, qty, price}]
    status   = models.CharField(max_length=20, default='new')
    created  = models.DateTimeField(auto_now_add=True)
```

That is the whole schema of the company that would one day hold millions of stores. Three tables. No categories, no variants, no inventory, no customer accounts, no payments. An order is a phone number and a JSON blob of what they wanted.

One decision in those twenty lines mattered more than all the others, and I did not know it at the time. Every `Product` and every `Order` points at a `Store`. There is one application, one database, one set of tables, and every row carries a `store_id`. The storefront is served from `mydukaan.io/<slug>`: Django looks at the slug in the URL, finds the store, and shows that store's products, and nobody else's.

This is called **multi-tenancy**, and specifically the **shared-schema** flavour of it, where every tenant lives in the same tables separated by a key. The alternative, a separate database or even a separate server per shop, was never on the table; we had one Droplet and two days. But shared-schema multi-tenancy is what let a single Nginx config, a single cache, a single read replica and eventually a single global edge serve every store at once. It is also what made the two hardest features in this book possible: custom domains (Chapter 18) are just another way to find a `store_id`, and the enterprise shard (Chapter 19) is just a router deciding which database a `store_id` lives in. The price of the decision is that every query you ever write must filter by store, forever, and one missing `WHERE store_id = ...` shows one shopkeeper another shopkeeper's orders. We would learn to fear that clause.

**Saturday, 2 PM.** Login. Our users were kirana owners and home bakers, and a username-and-password form would have lost half of them at "confirm password." So: phone number, OTP, done. No email, no password, no reset flow, no "forgot password" support tickets, ever. We did not build the OTP system; we used **Firebase Authentication**, which sends the SMS, verifies the code and hands Django a token, so the whole login took an afternoon and cost a fraction of a rupee per signup. That decision is why a seller could go from the link to a live store in under a minute, and it is the one part of the weekend's code that survived the longest.

**Saturday, 7 PM.** The storefront template. One page, designed for a phone screen first, because the seller's customers were going to open the link inside WhatsApp on a five-inch Android. Store name at the top, products in a grid, tap to add, a basket, a phone-number field and an Order button. No desktop layout at all; on a laptop it was a phone-shaped column in the middle of the screen, and we shipped it that way.

**Saturday, 11 PM.** Images. A seller adds a product by picking a photo from the gallery, and a photo from a 2020 Android gallery is a 3 to 5 megabyte JPEG. We did nothing to it. `ImageField` wrote the raw file to the Droplet's 20GB disk under `/media/products/`, and Nginx served it straight from there. No resizing, no compression, no CDN. It was the right call for a Saturday night and a terrible one for every day after. Those raw images were a meaningful share of the 512MB server's misery in Chapter 1, and the whole of Chapter 12 is the story of fixing what we did not do at 11 PM that night.

**Sunday, 9 AM.** Orders. When a customer tapped Order, Django saved a row and showed "Order placed, the seller will contact you." And then: nothing. No SMS, no WhatsApp, no push. The seller found out about the order by opening the Dukaan app and looking at the orders list. That was the entire notification system at launch. We knew it was thin, and we shipped it anyway, because the skateboard's job was to find out whether anyone would create a store, not whether they would enjoy running one. How we fixed it, with a rack of phones and SIM cards from the village, is at the start of Chapter 3.

**Sunday, 3 PM.** Deployment. There was no pipeline. There was a Git repository, and on the server a copy of it. Shipping a change meant:

```
ssh root@mydukaan.io
cd /srv/dukaan && git pull
sudo systemctl restart gunicorn
```

Three commands, twenty seconds, straight into production. It felt like power. It was the process that Chapter 6 exists to apologise for.

**Sunday, 8 PM.** Suumit created the first store, as a test, and then deleted it, because he wanted the first real one to be a shopkeeper's. We opened the Django admin, Mission Control, in one window and WhatsApp in another, and posted the link into the communities we had built over seven years of blogging and agency work: a few thousand founders, marketers and small business owners who already knew our names.

Then we waited.

The first store appeared in the admin within minutes. Then three. Then a shop selling snacks in Pune called **Gavran Misal**, which would go on to appear in half the chapters of this book, uploaded a menu. By midnight there were dozens, and the people creating them were not the founders in our groups. They were the shopkeepers those founders had forwarded the link to.

The skateboard was built. Somebody was riding it. We went to bed at 1 AM on Monday not knowing that the thing we had just launched would, within a few weeks, be one of the fastest-growing products in the country, or that in a few weeks more it would wake me up at 3:14 in the morning.

## Chapter 2: Key Takeaways

- **An MVP tests one hypothesis. Ours was "will a shopkeeper create a store in 30 seconds?" Every feature that did not test that was cut.**
- **Ship with the stack you already know. Switching frameworks to gain a benchmark costs more time than the benchmark will ever return.**
- **Pick a relational database for anything with orders, payments or inventory. ACID guarantees are what stop a half-finished order from corrupting your data.**
- **Choose Postgres over MySQL when you expect to grow: features like LISTEN/NOTIFY, JSONB and partial indexes become load-bearing later, at zero cost today.**
- **A $5, 512MB VPS handles your first few thousand users. Put the server in the region closest to those users; latency starts at the data center.**
- **Never expose an application server directly. Nginx in front serves static files and absorbs connections; Gunicorn runs multiple workers behind it so one slow request does not block the rest.**
- **Shared-schema multi-tenancy (one app, one database, a tenant key on every row) is the cheapest way to serve many customers and the most flexible later. Its tax is that every query must filter by tenant, forever.**
- **For users who are not computer people, phone-number OTP login beats email and password. Outsource the SMS and verification to a provider; it is not your product.**
- **Decide on day one what you will deliberately not build (notifications, image processing, payments) and write the list down. Each item is a future chapter, and knowing that is the difference between a shortcut and a mistake.**

## Chapter 3: The Great Divorce: Separating the App and the Database

### The Morning After

The launch was a blur. After the 48-hour hackathon, we shared the link to our freshly built MVP in a few WhatsApp groups for small business owners. We didn't know what to expect. Maybe a handful of signups, some polite feedback, and then a slow fade into obscurity.

What happened instead was an explosion.

It turned out our hypothesis was right. The pain of the "WhatsApp PDF" problem was so acute that sellers were desperate for a solution. Our simple, no-frills tool was exactly what they needed. The link was forwarded from one group to another. We went from a dozen users to a few hundred, and then to a few thousand, all in a matter of days. Each new store owner would add their products and then share their own mydukaan.io link with their customers, who in turn were often small business owners themselves. The growth was viral.

With the growth came the requests, and the requests taught us what we had actually built. The first was notifications. A seller would get an order and not know it for an hour, because our skateboard had no way to tell them. The buyer, in turn, had no idea whether the order had been seen. The obvious answer was WhatsApp, which was where all of these people already lived. The official WhatsApp Business API, in 2020, was expensive and nearly impossible for a two-week-old company to get.

So we did what you do. We called people back home in the village and asked for SIM cards. Ten here, twenty there. We put them into a rack of cheap Android phones, wrote scripts to drive the phones, and started sending order notifications from them, one SIM at a time, rotating before any single number tripped a spam filter. At the peak this contraption was sending twenty to fifty thousand WhatsApp messages a day. It was ugly, it was fragile, and every seller who got a "New order!" ping on their phone within seconds thought we were a far bigger company than we were. We replaced it with the real API as soon as we could get one. I still think of it as the most honest piece of engineering we ever did.

The second lesson was that we had no idea what people would sell. We had built a product form with a name, a price and one photo, imagining Maggi packets and sarees. Then the sellers arrived. T-shirt sellers wanted sizes. Shoe sellers wanted colours. Bakers wanted "half kilo" and "one kilo" as options on the same cake. And one afternoon a seller called support, very politely, to explain that he was selling land, that land in his part of the country was sold by the guntha, and that the only unit our product form offered him was kilograms. Could we please add guntha? We added guntha.

It was the most exhilarating feeling in the world. Every refresh of our Django admin panel showed new stores popping up from all over the country. We were watching our idea, our "skateboard," come to life in real time. But underneath the excitement, a quiet sense of dread was beginning to grow.

The app was getting slow.

Pages that used to load instantly now took a few seconds. The admin panel would sometimes hang. We were getting the first few messages from users: "Site is not opening," or "Is the server down?" We were running around like frantic firefighters, restarting the server every few hours, a crude fix that was becoming less and less effective. Our tiny kitchen was being overwhelmed by our own success.

And then, it happened. The 3 AM phone call. The crash. The story that opened this book.

That night was the climax of our initial, naive growth phase. Our single, overworked server, the $5 DigitalOcean Droplet that had been our entire universe, finally gave up. It was the inevitable, painful death of our first architecture.

The next morning, after no sleep at all, Suumit and I were on a call. The immediate fire was out; the Droplet was now eight times the size it had been at midnight and the stores were loading. But we both knew what the resize was. It had moved the wall further away. It had not removed it.

"Forty dollars a month is fine," Suumit said. "But you said weeks. What is the actual problem?"

I had spent the hours since dawn with the dmesg output, the htop screen and the notebook, and the answer was no longer about memory alone.

"The database," I said. "The database is choking everything else to death."

#### Where the Chef Was Spending His Time

The htop screen from the night before had told us where the chef was spending his time, and it was not cooking. The processes at the top of the list were all PostgreSQL. Our one server was spending most of its life reading and writing to disk on behalf of the database, and the Python code that actually built the pages was getting whatever CPU was left over, which, by 3 AM, was nothing.

#### Application Work and Database Work

A web application does two fundamentally different kinds of work, and they want different machines.

- **Application work is CPU-bound.** Django deciding which products to show, totalling an order, checking a login: this is computation. It wants a fast processor and enough RAM to hold what it is working on.
- **Database work is I/O-bound.** PostgreSQL's job is to get bytes onto and off the disk, reliably, as fast as the disk allows. It wants fast storage, lots of RAM for caching, and to be left alone.

Put both on one machine and they fight. Every disk read the database issues is CPU time the application does not get; every page the application renders is memory the database cannot use for its cache. Neither does its job well, and the symptoms look like a slow app when the cause is a crowded box.

"We need to separate them," I told Suumit. "The database gets its own server. The app gets its own server. They talk over the network."

Two servers instead of one. Our first real architectural change, and it meant moving every user, product and order we had, live, from one machine to another, with thousands of sellers depending on us not to lose any of it.

### The Migration Playbook

We wrote the steps down like a pre-flight checklist before touching anything. In an operation like this you do not improvise.

**Before:** one Droplet running Nginx, Gunicorn, Django and PostgreSQL. **After:** the same Droplet running only the app, and a second, storage-optimised Droplet (faster NVMe disk, more RAM per CPU) running only PostgreSQL, with its firewall allowing connections from exactly one IP address: the app server's.

![Figure 3.1: The great divorce. Before, Nginx, Gunicorn, Django and PostgreSQL shared one Droplet; after, the database has its own machine, reached over the private network on port 5432 with the firewall open to the app server's IP alone.](figures/fig-3-1.svg)


Here is the playbook, because sooner or later every engineer has to move a live database and nobody tells you how.

**Step 1: Prepare the new home.** Spin up the database server. Install PostgreSQL and nothing else. Lock the firewall to the app server's IP. An empty, isolated, purpose-built machine.

Two things about that machine that the tutorials skip. First, the two Droplets talked over DigitalOcean's **private network**, the `10.x.x.x` addresses you will see in every config in this book, so database traffic never crossed the public internet and the round trip was shorter for it. Second, a freshly installed PostgreSQL is configured for a laptop. Its default `shared_buffers` is 128MB, which means a dedicated 8GB database server would have used a sixteenth of its memory for the one thing it existed to do. Three lines in `postgresql.conf` fix that, and the rules of thumb have not changed in a decade:

    shared_buffers = 2GB          # ~25% of RAM: Postgres' own cache of table pages
    effective_cache_size = 6GB    # ~75% of RAM: what the planner assumes the OS will cache too
    work_mem = 32MB               # per sort or hash, per query; keep it modest or 50 queries × 32MB bites you

Half the "snappier" that sellers reported the next day came from separating the servers. The other half came from the database finally being allowed to use the memory it was sitting on.

**Step 2: Snapshot the live database.** You cannot copy a running database's files; they are changing underneath you. `pg_dump` reads the whole database, every table, row and constraint, and writes a single SQL file that can recreate it from nothing.

```
pg_dump -U postgres dukaan_prod > dukaan_backup.sql
```

The database was about 2GB at the time, and the dump took a few minutes. That is the sweet spot for this method. Past a few tens of gigabytes a dump-and-restore means hours of downtime, and you switch to `pg_basebackup` or logical replication, which copy the data while the old server keeps serving and then catch up the difference. At 2GB we did not need the ceremony.

**Step 3: Transfer and restore.** Copy the file to the new server and replay it.

```
scp dukaan_backup.sql root@142.93.218.155:/root/
psql -U postgres -d dukaan_prod < dukaan_backup.sql
```

A few minutes later we had a perfect clone, on its own machine, while the original was still live and serving users.

**Step 4: The switch.** The only part that needs downtime, and the part where you find out whether the checklist was any good.

- **Maintenance mode on.** No new writes. Visitors saw "Dukaan is undergoing a quick upgrade. Back in 5 minutes."
- **Final sync.** Repeat steps 2 and 3 for the handful of changes since the first snapshot. With writes stopped, it takes seconds.
- **Change one line.** In Django's settings, `HOST: 'localhost'` became `HOST: '142.93.218.155'`.
- **Restart.** `sudo systemctl restart gunicorn`. For the first time, our application reached across a network to find its data.
- **Test everything.** Login, store page, add a product, place an order. All green.
- **Maintenance mode off.**

Total downtime: about three minutes. Sellers told us the site felt "snappier" the same afternoon. We had survived our first architectural upgrade.

Two things changed that day that were not on the checklist. The application server, now free of the database and sitting on 4GB of RAM, finally got the Gunicorn worker count the Chapter 1 arithmetic said it should have had: `2 × cores + 1`, five workers on two cores, with memory to spare for the first time.

And `pg_dump` did not go back in the drawer. From that night a cron job ran it at 3 AM, every night, into a `/backups` folder on the database server, keeping seven days, and we turned on DigitalOcean's weekly Droplet snapshots for both machines. I want to be honest about what that was and was not. A backup folder on the same disk as the database protects you from a bad migration, a fat-fingered `DELETE`, a bug that corrupts a table: the things that actually happened to us. It protects you from nothing if that disk dies, and the snapshot, a week old at worst, was the only thing standing between us and that. We knew it, we wrote it on the list of things to fix, and the proper answer, every change shipped off the machine to object storage as it happens, arrives in Chapter 22. For a two-person company in its first month, a nightly dump and a weekly snapshot was a defensible floor. It is the floor. Do not go below it.

### The New Bottleneck

Every bottleneck you clear reveals the next one. Ours arrived quietly. The crashes stopped, but some pages still felt sluggish, and the reason was something that had cost us nothing the day before: **network latency**.

#### The Cost of a Network Call

When app and database shared a machine, a query was a function call away. Now every query left the server, crossed the data center's network to another machine, and came back. In the same Bangalore data center that round trip was 1 to 2 milliseconds. Trivial, once.

But a page does not make one query. To render a store we fetched the store, then its categories, then the products in each category, each as a separate call. A single page load could make 20 to 50 database round trips.

> 50 trips × 2 ms = 100 ms

A tenth of a second of pure waiting, added to every page, while both servers sat idle. You cannot buy your way out of latency with bigger hardware. You have to make fewer trips.

#### The Missing Index

Before we made fewer trips, we found that some trips were slow on their own, and they were getting slower every day.

The culprit was a page we had barely thought about: order status. A customer who had ordered from a store could come back to the link, type their phone number, and see where their order stood. Sellers loved it because it stopped the "where is my order" WhatsApp messages. Customers used it constantly. And it had started taking three to four seconds.

The query behind it was one line of Django:

```
Order.objects.filter(customer_phone=phone).order_by('-created')
```

PostgreSQL has a command that tells you exactly what it did to answer a query, and it should be the first thing you reach for when one is slow:

```
EXPLAIN ANALYZE SELECT * FROM orders WHERE customer_phone = '98xxxxxx12' ORDER BY created DESC;

 Seq Scan on orders  (cost=0.00..19842.00 rows=4 width=180) (actual time=0.03..412.7 rows=3 loops=1)
   Filter: (customer_phone = '98xxxxxx12')
   Rows Removed by Filter: 612,338
```

**Seq Scan.** Sequential scan. To find this customer's three orders, the database read every one of the 612,000 orders in the table and threw away all but three. 412 milliseconds, per lookup, and growing in a straight line with the order count. Every day we succeeded, this page got slower.

An **index** is the fix, and it is exactly what it sounds like in a library: a card catalogue, kept sorted, that tells the librarian which shelf to walk to instead of reading every book. Django had already built one for us on `store_id`, because it indexes every foreign key automatically, and on `slug`, because `unique=True` implies one. Nobody had asked for one on `customer_phone`, so there was none. Two lines in the model:

```
class Meta:
    indexes = [models.Index(fields=['customer_phone']),
               models.Index(fields=['store', '-created'])]
```

![Figure 3.2: A sequential scan reads all 612,338 orders to find three; an index on customer_phone is a sorted list that points straight at them, 412 ms down to 0.4 ms.](figures/fig-3-2.svg)


One migration later:

     Index Scan using orders_customer_phone_idx on orders  (actual time=0.02..0.41 rows=3 loops=1)

412 milliseconds to 0.4. A thousand times faster, from two lines, with no new hardware. (Those two lines also carried a trap we did not know about yet: creating an index on a large table blocks writes while it builds. Chapter 6 is where we learned that, the expensive way, and the word `CONCURRENTLY` that avoids it.) The second index, on `(store, created)`, did the same for the seller's own orders list, which sorted thousands of rows by date on every page load.

Indexes are not free, which is why you do not put one on every column. Each index is another structure the database must update on every `INSERT` and `UPDATE`, so a table with ten indexes writes ten times as much as a table with one, and that cost lands exactly on the writes that Chapter 5 will show you are the scarce resource. The rule we kept: index every column you filter or sort by on a hot path, nothing else, and let `EXPLAIN ANALYZE` be the judge. The words "Seq Scan" on a large table, in a query that runs on every page, are a bug.

#### Fewer, Smarter Trips

- **The N+1 query problem.** Fetch 10 stores (1 query), then loop and fetch each store's products (10 more). Eleven round trips for one list. It is the single most common performance bug in web applications, and we had it everywhere.
- **`select_related` and `prefetch_related`.** Django can be told, up front, that you will need the related rows too. It fetches the 10 stores in one query and all their products in a second, then joins them in memory. Eleven trips become two. Applying this across the codebase was the biggest single speed-up we got that month.
- **Connection pooling with PgBouncer.** Opening a fresh TCP connection and authenticating to Postgres for every request costs several milliseconds and a chunk of database memory. PgBouncer sits between the app and the database and keeps a pool of connections open, handing them out instantly. It also caps how many connections Postgres ever sees, which later saved us from a very different outage.

### Why We Stuck with SQL

The obvious question at this point, especially in a world that talks about MongoDB and Cassandra as the scalable choice: why keep a traditional relational database at all?

Because the two families make opposite promises, and only one of them was the promise we needed.

**Relational databases (Postgres, MySQL) promise consistency.** Tables with strict schemas, enforced relationships, and **ACID** transactions: an order for five items either saves all five and updates inventory for all five, or saves nothing. Your data is never half-written.

**NoSQL databases (MongoDB, Cassandra, DynamoDB) promise flexibility and horizontal scale.** No fixed schema, easy spreading across many cheap machines, and, in exchange, **eventual consistency**: the system stays available and lets the copies catch up with each other later. Superb for feeds, sensor data and analytics, where a slightly stale read costs nothing.

For Dukaan the choice was not close.

- **Our data is relational by nature.** Orders have customers, products have stores, inventory has rules. The strictness was the feature.
- **Integrity is the product.** A seller who sees an order that was never paid for, or a payment with no order, stops trusting the platform. ACID is the thing that prevents that.
- **Our hard problem was reads, not writes.** Millions of customers viewing products, not millions of products being written per second. Postgres has a mature answer for read-heavy load, read replicas, and it is the subject of Chapter 5.

We did not have a big-data problem. We had an e-commerce transaction problem, and PostgreSQL was built for exactly that.

## Chapter 3: Key Takeaways

- **Application work is CPU-bound and database work is I/O-bound. Put them on one machine and every disk read steals CPU from your code. Separating them is the first scaling move, always.**
- **Move a live database with pg_dump, scp and psql: snapshot, copy, restore, then a final sync under maintenance mode. Done carefully, the downtime is minutes.**
- **Lock the database server's firewall to the application server's IP. Nothing else on the internet should be able to open a connection to it.**
- **A network round trip inside one data center costs 1 to 2 ms. A page that makes 50 queries pays 100 ms before any work is done. Count your queries.**
- **The N+1 query is the most common performance bug in web apps. select_related and prefetch_related turn 11 round trips into 2.**
- **Use a connection pooler (PgBouncer). Opening a Postgres connection per request wastes milliseconds and memory, and an unbounded connection count will eventually take the database down.**
- **Run EXPLAIN ANALYZE on every slow query. "Seq Scan" on a large table in a hot path is a bug; an index on the filtered or sorted column turns a 400 ms scan into a sub-millisecond lookup.**
- **Index what you filter and sort by on hot paths, and nothing else. Every index is paid for on every write.**
- **A default PostgreSQL install is tuned for a laptop. On a dedicated server set shared_buffers to ~25% of RAM and effective_cache_size to ~75%, or most of the machine goes unused.**
- **The minimum backup is a nightly pg_dump plus a periodic machine snapshot. A backup on the same disk as the database protects against bad code, not against the disk; ship it off the box as soon as you can afford to.**
- **Choose ACID when integrity is the product: orders, payments, inventory. Choose eventual consistency only where a stale read is harmless.**

## Chapter 4: The Traffic Cop: An Introduction to Load Balancing

### The Kitchen on Fire

There is a dangerous period in a startup's life that comes after you solve your first real crisis. It is called calm.

After the divorce the system hummed. The app was fast, the graphs were low and flat, and our routine shifted from firefighting to watching the user count climb. For a brief, glorious moment we felt invincible.

Then a seller from Surat who made handmade textiles shared her Dukaan link in a Facebook group with a few hundred thousand members, on the same afternoon that a tech blog ran a small feature on us. The two waves arrived together.

My phone buzzed. Not Suumit this time; the monitoring. *High CPU on App Server.* A minute later: *CRITICAL: CPU at 100% for 5 minutes.* Then Suumit, short and weary.

**"Ab kya hua?"** *What happened now?*

I SSH'd in and went straight to htop. The database server was fine: low CPU, stable memory, the library quiet and organised. The application server was a bloodbath. CPU pinned at 100 percent, the process list a scroll of Gunicorn workers trying and failing to keep up. Alive, but unresponsive. To the outside world, Dukaan was down again.

The chef no longer had to run the pantry. But a thousand customers had just walked into the restaurant at once, and one chef can only cook so fast. We had hit the limit of one machine, and that forced the choice every scaling company eventually faces.

There was a second pattern in those weeks that pushed us the same way. The Droplet itself was fine; Linux did not fall over. It was the application that kept dying. Gunicorn would wedge under a burst of traffic, or a bad request would take a worker down, or a deploy would restart it at the wrong moment, and for the thirty seconds it took to come back, every seller in the country was offline. One copy of the application meant one copy of every bug. That is not a capacity problem, and no amount of RAM fixes it.

#### Scaling Up or Scaling Out

**Scaling up (vertical)** is the intuitive move: replace the chef with a faster chef. Shut down the Droplet, pick the plan with 8 CPUs and 16GB of RAM instead of 2 and 4, turn it back on. No code changes, no new architecture. It has three flaws, and they are fatal:

- **Price grows faster than power.** Twice the server does not cost twice as much; it costs four or eight times as much.
- **It ends.** Eventually you are on the largest machine your provider sells, and there is nothing bigger to buy.
- **It is a single point of failure.** One very expensive server, and when it needs a reboot for a kernel patch, or its disk dies, the whole business is offline.

**Scaling out (horizontal)** is the less intuitive move: keep the chef and hire three more exactly like him. A fleet of small, identical servers instead of one big one.

- **Cheap.** Commodity machines, added one at a time.
- **Practically limitless.** Four servers, forty, four hundred; the architecture does not care.
- **Fault-tolerant.** One server dies, the other three keep cooking. Slower for a while, but open. This is the property that matters most, and it is the one vertical scaling can never give you.

The cost is one new problem: with four identical servers, when a request arrives, who takes it?

That decision is a job, and the thing that does it is called a **load balancer**.

### The Traffic Cop

#### What a Load Balancer Does

A load balancer is a server whose only job is to sit in front of your application servers and spread incoming traffic across them. To the internet, the load balancer *is* your site: one address, one front door. Behind it may be two servers or two hundred, and no visitor ever knows.

Load balancers come in two kinds, named for the layer of the network they work at. A **Layer 4** balancer forwards TCP connections without looking inside them: fast, dumb, and blind to what is being asked for. A **Layer 7** balancer reads the HTTP request, so it can route by hostname, by path, by header, and can terminate TLS. Nginx is Layer 7, and that single fact is why, chapters from now, one address will be able to send `/api` to one service and `/` to another.

The picture that works is the manager at a supermarket checkout. One cashier and a long queue is your single server. Open four counters and let people pick at random, and one line is still long while another sits empty. Put a manager at the front who sends each customer to the next free counter, and the whole floor moves. The manager also watches the cashiers: if one faints, nobody else is sent to that counter until it is open again. That watching is called a **health check**, and it is the half of load balancing that keeps you online when a server dies.

#### Round Robin or Least Connections

The manager needs a rule for where to send the next person. Two rules cover almost every real case.

- **Round robin.** Request 1 to server A, 2 to B, 3 to C, 4 back to A. Simple, and blind: it assumes every request costs the same. If server B picks up a ten-second request, round robin keeps sending it new work anyway.
- **Least connections.** Send each request to the server currently handling the fewest. A server stuck on a slow request has more open connections and automatically gets a rest. Slightly more bookkeeping, far fairer under real traffic, where some pages are ten times heavier than others.

We chose least connections and never looked back.

### Our First Traffic Cop

The load balancer we needed was already installed. **Nginx**, the waiter from Chapter 2, is also a world-class load balancer; it takes a few extra lines of configuration to teach it the job.

I spun up a second, identical application server. Then, on the first server, the one our domain pointed to, I added two blocks to `/etc/nginx/nginx.conf`:

```nginx
# The fleet. To scale, add a line.
upstream app_servers {
  least_conn;
  server 10.132.2.31 max_fails=3 fail_timeout=30s;   # app server 1 (private IP)
  server 10.132.4.55 max_fails=3 fail_timeout=30s;   # app server 2
}

server {
  listen 443 ssl;
  server_name mydukaan.io;
  ssl_certificate     /etc/letsencrypt/live/mydukaan.io/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/mydukaan.io/privkey.pem;

  location / {
    proxy_pass http://app_servers;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  }
}
```

The `upstream` block defines the fleet, `least_conn` sets the rule, and `proxy_pass` hands every request to the group. Three details in that file are the difference between a demo and a production load balancer.

- **`max_fails` and `fail_timeout` are the health check**, and it is a passive one. Open-source Nginx does not probe your servers; it notices a server is dead when real requests to it fail. Three failures in a row and it stops sending traffic there for thirty seconds, then tries again. The honest consequence: for the few seconds between a server dying and the third failed request, some users get errors. Active probing, where the balancer pings each server every second, is a paid Nginx feature or a different tool, and we lived without it for a long time.
- **`X-Real-IP` and `X-Forwarded-For`** carry the visitor's real address to the application. Without them, every request Django sees comes from `10.132.x.x`, the load balancer. Your analytics show one very busy visitor, your rate limiter blocks the whole country at once, and your fraud checks are blind. Forgetting these headers is the most common load-balancer bug in the world.
- **TLS stops here.** The certificate for mydukaan.io lived on the load balancer, from Let's Encrypt, and the hop from the balancer to the app servers was plain HTTP over the private network. One certificate, one place to renew it, and the app servers never touch cryptography. It is the standard pattern, and the question of what happens when you have ten thousand certificates instead of one is the whole of Chapter 18.

Reload Nginx, and we had a load balancer. If app server 1 died, the balancer would notice within a few requests and every new request would flow to app server 2. For the first time we had a system that could lose an application instance and stay up, which, given how often the application was the thing that died, was the point.

![Figure 4.1: Nginx as load balancer, spreading requests across two app servers with least_conn, both talking to one database. Every request now passes through one Nginx process on one Droplet: a new single point of failure.](figures/fig-4-1.svg)


We did not need **sticky sessions**, the `ip_hash` option that pins a visitor to one server, because Django kept sessions in the database rather than in the process. That was luck more than design, and it turned out to be the first instance of a rule we would spend the next section learning the hard way.

#### The Second Server Breaks the Images

The morning after the second app server went live, the support channel filled with a complaint we had never seen: "half my product photos are missing." Not all of them. Half. Refresh the page and a different half.

It took me an embarrassingly long minute to see it. In Chapter 2 we had written uploaded images, raw, to the app server's local disk, and served them with Nginx from `/media/`. Now there were two app servers, each with its own disk. A seller uploaded a photo and the request landed on server 1, so the file lived on server 1. The next customer was routed to server 2, which had never heard of it. A broken-image icon, on exactly the requests least connections happened to send the other way.

This is the first law of horizontal scaling, and we had broken it within a day: **every server in the fleet must be interchangeable.** Nothing a request needs can live on one machine. Not uploaded files, not user sessions, not an in-process cache, not a counter in a global variable. The application must be **stateless**, and all the state must live somewhere every instance can reach: the database, a shared cache, object storage.

The fix that morning was a stopgap and I am not proud of it. We pointed `/media/` uploads and downloads at a single place, the database server's disk, with one Nginx `location /media/ { proxy_pass ... }` rule on the balancer, so both app servers read and wrote the same folder. It worked, it put file traffic on the one machine that least needed it, and it lasted a few weeks before we did it properly: images moved to **DigitalOcean Spaces**, their S3-compatible object storage, in the same Bangalore region as our Droplets. The phone uploaded the photo, the app server handed it to Spaces, and from then on no web server of ours held a file a user cared about. When we later moved to AWS, after the seed round and the hundred thousand dollars of credits that came with it, the same code pointed at **S3** instead, which is where Chapter 12 finds the images. The lesson is the same in every version: files belong in object storage, not on a web server, from the first day you have more than one.

![Figure 4.2: Where uploaded images lived over time: the app server's disk, then the database server's disk behind an Nginx proxy, then DigitalOcean Spaces, then AWS S3 after the seed round.](figures/fig-4-2.svg)


Deploys changed shape too. `git pull` and a restart on one box became the same thing on two, then three, and the first time someone forgot the third server, a third of the users ran last week's code for an afternoon. A shell loop over a list of IPs held for a while; Chapter 6 is where it stopped being enough.

From then on, when traffic grew, we did not panic. We spun up another Droplet, added one line to the `upstream` block, reloaded, and had a third chef in minutes.

#### The New Single Point of Failure

I should be honest about what we had built. Every request to Dukaan now passed through one Nginx process on one Droplet, and if that Droplet died, nothing behind it mattered. We had traded a single point of failure that broke every week, the application, for one that was much more reliable, a reverse proxy doing almost no work, and called it fault tolerance. That is a real improvement and it is not the same thing.

The textbook fixes are a second balancer with a floating IP that fails over between them (keepalived, or your cloud's managed load balancer, which is the same idea with someone else running it), and we got there in time. The permanent fix, the one where the address itself lives in many places at once, is Chapter 17, and it is a much longer story.

#### The Library Is Getting Crowded

But ten chefs cooking at once all need ingredients, and they were all running to the same library and shouting at the same single librarian. The bottleneck had moved. The application tier scaled in a line of config; the database was still one machine, and with a fleet of servers hammering it, its CPU was climbing and its queries were slowing. We had scaled the kitchen. The library was next.

## Chapter 4: Key Takeaways

- **Vertical scaling buys time, not a future: price grows superlinearly, it has a hard ceiling, and it leaves one machine as a single point of failure.**
- **Horizontal scaling is the only path to fault tolerance. A fleet of identical servers can lose one and stay online; a single big server cannot.**
- **A load balancer does two jobs: distributes requests and health-checks the servers behind it. The second job is what keeps you up when a machine dies.**
- **Use least connections over round robin. Real traffic is uneven, and least connections automatically rests a server that is stuck on a slow request.**
- **Nginx is a production-grade load balancer. An upstream block, least_conn, and proxy_pass are the whole configuration; you probably already have it installed.**
- **Horizontal scaling requires stateless servers. Uploaded files, sessions and caches must live where every instance can reach them, or users get a different site depending on which server they hit.**
- **Files belong in S3-compatible object storage from the day you have two servers. A web server's local disk is the wrong place for anything a user uploaded, and the S3 API means the provider can change later without the code changing.**
- **Nginx's open-source health checks are passive (max_fails / fail_timeout): a dead server is detected by failed real requests, so a few users see errors before traffic moves.**
- **Always forward X-Real-IP and X-Forwarded-For. Without them your application sees every visitor as the load balancer, and rate limiting, analytics and fraud detection all break.**
- **A single load balancer is a single point of failure. You have moved the SPOF, not removed it; a floating IP with a standby is the minimum, Anycast is the end state.**
- **Scaling the stateless tier moves the bottleneck to the stateful one. Once app servers are a line of config, the database becomes the next fire.**

## Chapter 5: The Bouncer at the Database Club: Read Replicas

Something shifts when a startup grows from a few thousand users to a hundred thousand. The early problems are loud: the server is down, the app has crashed, restart it, buy a bigger one. Past a hundred thousand the fires are replaced by a slow, creeping heat. Nothing crashes. Everything gets heavy. The fixes stop being brute force and start being surgery.

### The Traffic Jam Inside the Library

Life with the load balancer was good. A spike would hit, the app servers' CPU would climb, we would add a Droplet and watch the load settle. We had control.

Sellers passed 200,000, then 400,000, heading for half a million, and each seller had customers, so the people browsing Dukaan stores numbered in the millions. And the complaints changed shape. Not "the site is down." Slower, and worse:

- "My store takes 5–6 seconds to load for customers."
- "When I add a product it spins for a long time before it saves."

Worst between 11 AM and 5 PM. The app servers were fine, CPU spread evenly and rarely above 50 percent. The database server was not. CPU at 80 to 90 percent, disk I/O pegged. The isolated, powerful machine that had saved us in Chapter 3 was gasping.

"The database is slow" is an observation, not a diagnosis. We had to see what kind of work it was drowning in.

#### Reads, Writes and the 95/5 Split

A database does two kinds of work.

- **Writes** change data: `INSERT`, `UPDATE`, `DELETE`. They take locks, they must be durable, and they are expensive. For us: a seller adding a product, changing a price, a customer placing an order.
- **Reads** fetch data: `SELECT`. No locks to speak of, cheap individually, and for us: every customer opening a store page.

We put a query analyser on the database, and the pattern it showed has a name because every web application has it.

**The 95/5 split.** Of every hundred queries, ninety-five were reads and five were writes. Obvious in hindsight: a seller edits her catalog a few times a day, and thousands of customers look at it.

The problem was not the volume alone. It was that one database has one queue. Ninety-five casual readers and five authors stood in the same line to talk to the same librarian, and the authors, whose work was the one that mattered to the seller pressing Save, waited behind the crowd. That is why saving a product spun: a critical write stuck behind hundreds of anonymous reads.

The fix was to stop pushing everyone through one door.

### The Bouncer and the VIP Entrance

In database architecture the separate door is called **replication**: keep more than one copy of the database, each with a job. The arrangement we built is **primary/replica**.

Picture a nightclub.

- **The primary is the VIP room.** It is the single source of truth, and it takes **all writes**. Every change, a new product, a price edit, an order, is registered here, past a bouncer who makes sure it is legitimate and recorded. Sellers' requests go here.
- **The read replica is the dance floor.** A live, near-instant copy of everything in the VIP room, open to the public, and it takes **only reads**. Thousands of customers can look around at once. None of them can change anything. If the crowd grows, you open a second dance floor.

Reads and writes could now be scaled independently, which is the whole trick.

#### How Streaming Replication Works

PostgreSQL does this natively. The primary writes every change, before it applies it, to an ordered journal called the **Write-Ahead Log (WAL)**. A replica connects to the primary and subscribes to that stream; the primary ships each new WAL record over a private network connection as it is written; the replica replays the records in order on its own copy. The replica is a mirror running milliseconds behind reality. You spin up a server, give it one configuration line pointing at the primary, and it builds itself.

![Figure 5.1: Primary and read replica. The router sends sellers' writes to the primary and customers' reads to the replica, which replays the primary's write-ahead log a few tens of milliseconds behind.](figures/fig-5-1.svg)


We started with one replica, the same size as the primary, in the same data center. In normal hours it ran 10 to 50 milliseconds behind. Within a few months there were two, and the router below spread reads across both.

The application also had to learn there were two databases. In Django's settings we defined two connections, `default` for the primary and `read_replica`, and wrote a **database router**, a small class Django consults before every query:

```
class PrimaryReplicaRouter:
    def db_for_read(self, model, **hints):
        return 'read_replica'

    def db_for_write(self, model, **hints):
        return 'default'
```

Every customer loading a store page, dozens of `SELECT`s, went to the replica. Every seller hitting Save went to the primary. We deployed it, and the effect was immediate: store pages loaded instantly, saves were snappy, and the primary's CPU fell to almost nothing.

### The Ghost of Old Data

By every technical measure we had won. Then the support tickets started, and they were strange.

A seller, call her Priya, runs a jewellery boutique. She changes a necklace from ₹1,000 to ₹800 for a flash sale and hits Save. "Product updated successfully." She clicks View Store to check. The necklace says ₹1,000.

She goes back to the dashboard: ₹800. Back to the store: ₹1,000. Is it broken? Are customers being overcharged? She refreshes. ₹1,000. ₹1,000. And then, five seconds later, ₹800.

![Figure 5.2: Why Priya saw the old price. Her save wrote ₹800 to the primary; her next request read the replica before the WAL record had arrived and got ₹1,000 back. Seconds later the replica caught up.](figures/fig-5-2.svg)


Priya's Save was a write to the primary. Her View Store was a read from the replica, which at that moment was a fraction of a second behind. Nothing was broken. We had traded instant consistency for scale, and Priya was the one person for whom that trade was visible.

#### Replication Lag and the Consistency Spectrum

The WAL stream is fast, not instantaneous. The gap between primary and replica, **replication lag**, is usually milliseconds and under load can spike to a second or more. It is a physical property of having two copies, not a bug, and it drops you into a world with a vocabulary of its own.

- **Strong consistency:** after a write, every read, on any server, returns the new value. A single database gives you this for free. Banks insist on it.
- **Eventual consistency:** every copy will agree, given time, but "time" might be one second or five and nothing promises which. Social feeds live here; a like count a few seconds stale harms nobody.
- **Causal consistency:** the middle ground. If Priya changes a price and then looks at her own store, *she* is guaranteed to see her change, even if the rest of the world lags.

The moment we added a replica we had built an eventually consistent system, and the old principle behind that is the **CAP theorem**: a distributed data system cannot guarantee consistency, availability and partition tolerance all at once, and since network partitions are a certainty, every real system picks between the other two. We had picked availability. The dance floor stayed open even when it was a beat behind the VIP room.

For the customers browsing, 99.9 percent of our reads, a one-second-stale price was invisible. For the seller who had just made the change, it was a broken product.

#### Read Your Own Writes

You cannot remove the lag, so you make the application smarter. The pattern is called **read-your-own-writes**, and it is causal consistency implemented in about twenty lines.

1.  Priya saves a price. The write goes to the primary.
2.  The application sets a short-lived flag in her session: *this user wrote something in the last 60 seconds*.
3.  She refreshes her store. The router checks the session, sees the flag, and sends her reads to the **primary** instead of the replica.
4.  The primary has the latest data. She sees ₹800 immediately.
5.  The flag expires. Her next reads go to the replica as usual, long after the change has replicated.

Everyone else keeps the scalability of the replica. The one person who just changed something gets the primary, and the illusion of strong consistency exactly where it matters.

A rule we kept after that: decide, feature by feature, which reads can tolerate staleness. A "total stores" counter on an admin page can be thirty seconds old. A seller's own catalog, thirty seconds after she edited it, cannot.

**The nastier version of the same bug.** Priya's case spans two requests. The one that bit us first spans one. A customer places an order; the view inserts the row on the primary and then, in the same request, reads it back to render the confirmation page. The router sends that read to the replica. The replica has not seen the row yet. The customer who just paid sees "Order not found." Every team that adds a router meets this bug within a week. The fix is to pin reads that immediately follow a write to the primary, explicitly, `Order.objects.using('default').get(id=order.id)`, or, more robustly, to have the router route every read in a request that has already written. We did the second, and the rule is worth carving into the wall: **a read that depends on a write you just made never goes to a replica.**

**What else belongs on the replica.** Once you have a read-only copy, give it the readers that were quietly hurting the primary. The nightly `pg_dump` from Chapter 3 moved to the replica that week, so the backup never again competed with sellers for the primary's disk. So did the admin reports, the "how many stores signed up today" queries that scan whole tables, and later the analytics. Anything that reads a lot and can be a minute stale is replica work by definition.

### The Replica Is Also a Spare

We had built the replica to make reads fast. It took a while to notice we had also built, for the first time, a database that could survive the primary dying.

A streaming replica holds everything the primary holds, minus the last few milliseconds. If the primary disappears, you can **promote** the replica, one command, `SELECT pg_promote();`, and it stops replaying WAL and starts accepting writes. Point the application's `default` connection at it, and you are back, having lost only whatever had not yet streamed across. The old primary, if it ever comes back, is now the one that is wrong, and must be rebuilt as a replica of the new one rather than allowed to take writes again.

That last sentence is why we never automated it. The nightmare of database failover is **split-brain**: a network glitch makes the automation think the primary is dead, it promotes the replica, the primary was fine all along, and now two databases are both accepting writes with no way to merge them. Tools exist to do this safely, Patroni and repmgr are the usual ones, using a consensus store so that only one node can ever believe it is primary. For a two-person team they were more machinery than we could run well, so our failover was a runbook and a human: an alert, a person confirming the primary was really gone, the promote command, a config change, a restart. Minutes, not seconds, and no split-brain.

We needed it exactly once, and not on DigitalOcean. Years later, on AWS, the EC2 instance running our primary simply stopped responding: not crashed, not rebooted, stuck, in the way that cloud instances sometimes are, with the console showing a healthy machine and nothing answering on it. Writes hung. The runbook ran. The replica was promoted, the application repointed, and the whole thing took under ten minutes from the alert, with a few seconds of orders lost to lag. The instance came back on its own an hour later, confused, and was wiped and rebuilt as a replica. The replica we had added for speed had just saved the company from an afternoon offline.

#### Asynchronous or Synchronous

The lag that confused Priya exists because streaming replication is **asynchronous** by default. The primary commits a transaction, tells the client "done," and ships the WAL to the replica afterwards. Fast for the writer, and a window during which the replica is behind.

Postgres can be made **synchronous** instead: `synchronous_commit = on` with the replica named in `synchronous_standby_names`. Now the primary does not say "done" until the replica has written the WAL to disk and acknowledged it. The gap is zero. There is nothing for Priya to see. And every single write now waits for a network round trip and a remote disk, so write latency roughly doubles, and if the replica goes down, writes on the primary stall until you intervene. That is the CAP theorem from a few pages ago wearing a configuration setting: synchronous buys consistency with availability and latency; asynchronous buys the reverse. We stayed asynchronous and handled consistency in the application, because we were a storefront and not a bank, and a ten-millisecond lag was a far smaller price than doubling the cost of every order.

#### Measuring the Lag

A replica that is minutes behind is lying to every customer, and nothing in the application will tell you. You have to ask the database. On the primary:

```
SELECT client_addr, state,
       pg_wal_lsn_diff(pg_current_wal_lsn(), replay_lsn) AS bytes_behind
FROM pg_stat_replication;
```

and on the replica:

```
SELECT now() - pg_last_xact_replay_timestamp() AS replay_lag;
```

The first tells you how many bytes of WAL each replica has not yet applied; the second, how many seconds of history it is missing. We graphed both and alerted at five seconds. The alert fired for three reasons, always the same three: a bulk write, most often a seller importing a two-thousand-product catalog from a spreadsheet, which produced more WAL in a minute than the replica could apply; a long-running report on the replica, because Postgres pauses replay rather than yank a table out from under a query, for up to thirty seconds by default (`max_standby_streaming_delay`), after which it cancels the query; and once, a replica on a cheaper disk than the primary, which could never quite keep up and was replaced. Know the three, and a lag alert stops being a mystery and becomes a pointer at one of them.

## Chapter 5: Key Takeaways

- **Web traffic is roughly 95% reads and 5% writes. One database with one queue makes the critical writes wait behind the cheap reads.**
- **Read replicas scale reads horizontally. All writes go to the primary; the replicas replay its Write-Ahead Log and serve SELECTs. Routing is a few lines in the application.**
- **Replication lag is physics, not a bug: milliseconds normally, seconds under load. The moment you add a replica you have an eventually consistent system.**
- **Implement read-your-own-writes: route a user's reads to the primary for a short window after they write. It costs almost nothing and removes the "my change didn't save" ticket.**
- **Classify every read as lag-tolerant or not before you route it. Dashboards and public pages can be stale; a user's view of their own data cannot.**
- **A read that depends on a write you just made must go to the primary. Route it explicitly, or make the router send every read in a request that has already written to the primary.**
- **A streaming replica is also a hot standby. Promotion is one command; the dangerous part is split-brain, so either run Patroni/repmgr properly or keep failover a human-run runbook.**
- **Replication is asynchronous by default: fast writes, a lag window. Synchronous closes the window and roughly doubles write latency, and stalls writes if the replica dies.**
- **Measure lag from the database, not the app: pg_stat_replication on the primary, pg_last_xact_replay_timestamp on the replica. Alert on seconds. Bulk imports and long replica queries are the usual causes.**
- **CAP in one line: partitions will happen, so you are choosing between consistency and availability. Know which one you chose.**

## Chapter 6: "Don't Test on Prod, Bro!": The Staging Environment

Everything so far was a fight against outside forces: server limits, traffic spikes, physics. The glorious battles of scale. This chapter is about the other enemy, the one that gets more dangerous the more engineers you hire: ourselves.

### The Bug That Broke Everything

With a scalable architecture in place, we hired. Suumit and I became a handful of enthusiastic engineers, and the pace was exhilarating: a new payment option, a product filter, better order management, shipping every day.

Our deployment process was terrifyingly simple. An engineer wrote code on a laptop, checked it worked for them, pushed to GitHub, and a script put it on the production servers. Developer's brain to a live seller's screen in under five minutes. We thought it was agility. It was a trapeze act without a net.

One Tuesday afternoon a junior developer, call him Rohan, shipped a small feature: sort products by price. Sharp kid, two hours of work. On his laptop, against his test store of fifteen products, it sorted instantly. He pushed.

Five minutes later my phone exploded. Suumit, not calm.

"Subhash! Our top sellers are down! Gavran Misal, Jain Shikanji, all the big ones. Their stores won't load. They're calling me. WHAT HAPPENED?"

Servers fine. CPU fine. Memory fine. Not a scaling problem; a code problem. We pulled up the latest push and I saw it: a simple `ORDER BY price`, written in a way that was instant on fifteen products and timed out on two thousand. Rohan had shipped a bug that only hit our biggest customers, which is to say, exactly the ones who could afford to leave.

Ten minutes of adrenaline, an emergency revert, support channels flooding, stores back. Nobody had attacked us and nothing had broken. We had done this to ourselves.

That evening Suumit said the sentence that became the chapter title, and then the sensible version of it: "Pushing code from a laptop to the live site is insane. It's like a chef trying a new recipe for the first time on the Prime Minister. We need somewhere to test before it goes live."

#### The Three Environments

Our code existed in exactly two places: a developer's laptop and in front of paying customers. Professional teams have three.

1.  **Development: the test kitchen.** The developer's laptop. Messy, creative, consequence-free. No customer ever tastes a dish from here. Rohan's test kitchen was stocked for a small meal; it could not tell him what happened at a banquet.
2.  **Production: the dining room.** The live servers. Every dish has to be perfect, and every mistake is public.
3.  **Staging: the dress rehearsal.** The piece we were missing. An exact copy of the production kitchen, the same ovens, same staff, same ingredients, where every new dish is cooked under real conditions and served to internal testers before it ever reaches a paying table.

With a staging environment, Rohan's sort would have been tested against a copy of a two-thousand-product store, crashed there, and been fixed before a single seller noticed.

### Building the Mirror

A bad staging environment is worse than none; it gives you confidence you have not earned. The golden rule is that **staging must be as identical to production as you can make it**, because the differences are exactly where bugs hide: more RAM in staging and you never see the memory leak; a newer Python and the code works in rehearsal and dies on opening night; different firewall rules and a feature passes staging and fails in production.

![Figure 6.1: Three environments. Code moves from the developer's laptop to staging to production; a sanitised pg_dump flows back from production to staging every night, keeping the scale and none of the customer data.](figures/fig-6-1.svg)


So we replicated everything. Same Droplet sizes. Same Ubuntu, Python, Django, PostgreSQL, Nginx and Gunicorn versions, enforced by configuration scripts rather than memory. Same architecture: a staging load balancer, two staging app servers, a staging primary and replica. It doubled our server bill, which hurt, until we stopped calling it a cost and started calling it an insurance premium against the outage we had just lived through.

#### Seeding and Sanitising Data

An identical empty stage is still useless. Rohan's bug lived in the data, not the code: fifteen products versus two thousand. Staging needs production's *scale*.

The obvious answer, copy the production database into staging, is the one thing you must never do. That database holds names, phone numbers, addresses and order histories, and a staging environment is, by design, a place more people can reach with less care. Copying it there is a privacy breach and in many places a crime.

We built a nightly **seed-and-sanitise pipeline** instead:

- **Seed.** `pg_dump` the production database: a structurally perfect snapshot.
- **Sanitise.** Before loading it into staging, run it through a script that replaces every real name with "Test User 1234", every email with `testuser1234@example.com`, every phone number with a random one, and every price and order total with a realistic random value.
- **Preserve shape.** Delete nothing. A store with 2,000 products in production has 2,000 scrambled products in staging; a seller with 500 orders has 500.

It was the most maintenance-heavy piece of infrastructure we owned, and the most valuable: production's scale and complexity with zero real customer data.

### The Assembly Line

Three environments and a way to move code between them calmly. The old way, a developer sprinting from the test kitchen into the dining room holding a flaming pan, was replaced by a **deployment pipeline**, whose whole purpose is to make deployments boring. Boring means nothing is on fire.

Our first pipeline had five stations:

1.  **Pull request.** No more pushing to `master`. A developer opens a PR: here is my change, please review.
2.  **Code review.** At least one other engineer reads it before it goes anywhere, looking for the obvious bugs, the slow query, the security hole. The slow query that took down our top sellers would have lasted about ninety seconds in review.
3.  **Automated tests, then deploy to staging.** GitHub Actions runs the unit and integration tests; if they pass, the code lands on staging automatically.
4.  **Manual QA on staging.** Someone, the developer or a tester, works the feature like a user against the sanitised data: five products, five thousand products, mobile browser, does anything else on the page break.
5.  **Promote to production.** Merge to `master`, and the pipeline ships it. A deliberate, routine step instead of an event.

It changed the team more than the servers. We stopped being a group of people who could code and started being an engineering organisation. Chapter 24 is what this pipeline grew into once we were deploying to nine data centers at once.

### The Deploy That Locked the Orders Table

Staging catches the bugs that live in code. There is a class of bug it does not catch, because the bug is not in what the code does but in what the deploy does to the database on its way in. We met that class on an ordinary weekday afternoon, with the five-station pipeline working perfectly.

#### The Forty Seconds

The change was small. Sellers wanted to mark an order as "packed" before "shipped," so we added a column to the orders table: `packed_at`, a timestamp, nullable, default null. The migration was one line, generated by Django, reviewed, tested on staging against the sanitised copy of production, promoted. Routine.

At 12:40 PM, the busiest hour of the day, the pipeline ran the migration on production. The orders table had 1.4 million rows by then. And for forty seconds, nobody in India could place an order.

Here is what happened. In PostgreSQL, `ALTER TABLE ... ADD COLUMN` takes an **ACCESS EXCLUSIVE lock** on the table for the duration of the statement. Nothing can read or write the table until it is done. On a small table that is a millisecond and you never notice. Our column was nullable with no default, which on modern Postgres is instant; but the Django migration also created an index on it, and `CREATE INDEX` without a qualifier takes a lock that blocks every write to the table while it scans all 1.4 million rows. Forty seconds. Every `INSERT INTO orders` from every storefront in the country queued behind it, Gunicorn workers filled up waiting, the load balancer started returning timeouts, and for forty seconds Dukaan was, for the one thing that mattered, down.

Staging had run the same migration in two seconds, because the sanitised copy, for all its faithful row counts, was on a machine with no traffic. A lock that nobody is waiting for costs nothing. Staging reproduced the data; it could not reproduce the contention.

#### Migrations Are Deploys Too

A schema change is the most dangerous thing a deploy does, for two reasons that have nothing to do with whether the code is correct.

**Reason one: locks.** Some DDL statements in Postgres are instant and some are not, and the difference is not obvious from the SQL. The ones that bite:

- **`CREATE INDEX`** locks writes for the whole build. The fix is **`CREATE INDEX CONCURRENTLY`**, which builds the index in the background with the table fully available, at the cost of taking longer and not being allowed inside a transaction. Every index we added in Chapter 3 should have been created this way, and from that afternoon on, every one was. In Django that means `AddIndexConcurrently` from `django.contrib.postgres.operations` with `atomic = False` on the migration.
- **`ADD COLUMN ... DEFAULT <value>`** on Postgres versions before 11 rewrote the entire table to fill in the default, locking it throughout. Since Postgres 11 it is instant for constant defaults. Know your version.
- **`ALTER COLUMN ... TYPE`** rewrites the table. Always. There is no concurrent version; you add a new column, backfill, swap.
- **`ALTER COLUMN ... SET NOT NULL`** or a foreign key validates every row under a lock. The escape is `ALTER TABLE ... ADD CONSTRAINT ... CHECK (col IS NOT NULL) NOT VALID` first, then `VALIDATE CONSTRAINT` later, which only takes a weak lock, and then `ALTER COLUMN ... SET NOT NULL`, which on Postgres 12 and later sees the validated constraint and skips the scan.

Two habits make this survivable. Set `lock_timeout` to a few seconds in the migration session, so that a migration that cannot get its lock fails fast and loudly instead of queueing behind a long query and then blocking everyone who queues behind it. And run anything that touches a big table against a copy of production *under load*, or at least read the `EXPLAIN` of what the migration will do, before it runs at 12:40 PM.

**Reason two: old code and new code run at the same time.** A deploy across three app servers, or thirty Pods, is not instantaneous. For a minute or more, some servers run yesterday's code and some run today's, all against one database. If today's migration renamed a column, yesterday's code, still serving half your users, is now writing to a column that does not exist. The pipeline will show green. The errors will show in production.

The discipline for this is called **expand and contract**, and it turns one scary migration into several boring ones:

1.  **Expand.** Add the new column or table. Do not remove or rename anything. Old code ignores the new column; nothing breaks.
2.  **Deploy code that writes both** the old field and the new one, and still reads the old one.
3.  **Backfill** the new column from the old, in batches of a few thousand rows with a pause between, so you never hold a long lock or flood the replica with WAL (Chapter 5's lag alert fires if you do this in one statement).
4.  **Deploy code that reads the new column.** Writes still go to both, so a rollback to step 2 is safe.
5.  **Contract.** Deploy code that writes only the new column. Then, days later, when you are certain, drop the old one.

![Figure 6.2: Expand and contract across five deploys: add the new column, write to both, backfill in batches, read from the new one, then drop the old one. Old and new code can run side by side at every step.](figures/fig-6-2.svg)


Five deploys instead of one. Each one can be rolled back to the one before it. None of them locks anything for longer than a few milliseconds. We renamed `customer_phone` to `customer_mobile` this way, months later, and the only person who noticed was the one who wrote the migration.

#### Rollback Is a Feature

The emergency revert after Rohan's bug took ten minutes because we had never designed one. You need the undo before you need the pipeline, and the undo must be one command, because at 12:41 PM with Suumit on the phone you are not going to remember the clever way.

- **Version one, the git revert.** `git revert <commit>`, push, let the pipeline deploy it. Simple, and slow: a full pipeline run, tests and all, when the site is down.
- **Version two, the previous release.** Keep the last few deploys on disk as separate directories, `/srv/dukaan/releases/2020-08-14-1240`, with a `current` symlink pointing at the live one. Rollback is repointing the symlink and restarting Gunicorn. Seconds. This is what we moved to after the forty seconds, and it is what every deployment tool from Capistrano to Kubernetes does under the hood.
- **Version three, later.** `kubectl rollout undo`, which Chapter 13 will give us for free.

And the rule that ties this section to the one before it: **you cannot roll back code if the migration it shipped with was not backward-compatible.** If today's deploy dropped a column, yesterday's code cannot come back. That is the real reason for expand and contract. It is not just about the minute of mixed versions during a deploy; it is about keeping the escape hatch open for the next three days.

#### Configuration Lives Outside the Code

Three environments means three databases, three sets of credentials, three Redis hosts, three Firebase keys. Where did they live?

For the first few weeks, the honest answer is: in `settings.py`, in the repository, with an `if DEBUG:` around the production database password. Every engineer who cloned the repo had the keys to production. The day a junior engineer pushed a copy of the repo to a public GitHub account to show a friend his work is the day that ended, and we were lucky it was a friend.

The rule we adopted is the one the Twelve-Factor App manifesto states and everybody learns the hard way: **configuration lives in the environment, never in the code.** Every value that differs between dev, staging and production, hostnames, passwords, API keys, feature switches, is read from an environment variable. Each server has a `.env` file, outside the repository and outside the deploy directory, readable only by the application user, that sets them. The repository holds a `.env.example` with every key and no values. The pipeline does not know the production password; the production machine does. Later this moved into a secrets manager, but the principle never changed, and the test is simple: if your repository leaked tomorrow, what could an attacker log into? The right answer is nothing.

#### What the Tests Actually Tested

I called them "unit and integration tests" above, which is what everyone calls them, and I should say what they actually were, because the honest answer is more useful than the phrase.

They were thin. A few dozen tests, concentrated where a bug costs money: order totals, tax, the payment status transitions, the OTP flow, and the multi-tenancy boundary, a test that created two stores and asserted that store A's dashboard could not see store B's orders. We did not aim for coverage. We aimed for the places where a wrong answer is a refund or a lawsuit.

One kind of test earned its place more than any other, and it is specific to the problems of Chapter 3. Django can assert how many database queries a block of code performs:

```
def test_storefront_query_count(self):
    with self.assertNumQueries(4):
        self.client.get(f'/{self.store.slug}/')
```

If a change introduces an N+1, the storefront that used to render in four queries now renders in forty, and this test fails in CI before the code reaches staging. It is the cheapest performance test that exists, and it would have caught the 114-query page in Chapter 7 the day it was written.

#### Deploy Is Not Release

Staging catches bugs before users see them. Rollback undoes a deploy after they do. There is a third net between the two, and it is the one that let us sleep: **feature flags.**

A feature flag separates *deploying* code from *releasing* it. The new checkout flow ships to production behind a switch, off. Nobody sees it. We turn it on for our own test store and use it for a day in production, with production data, production load and production third-party services, which no staging environment can fully fake. Then for 1 percent of stores. Then 10. Then everyone. If anything goes wrong at any step, the switch goes off, instantly, with no deploy and no rollback. The code is still there; it is just not running.

At first the flag was a column on the `Store` table and an `if` in the view. Later it was a proper flag service with percentages and seller lists. The cookie trick you will meet in Chapter 8, where Nginx sends anyone carrying `use_new_storefront=true` to a different service, is a feature flag implemented at the load balancer, and once you see one you see them everywhere: every big platform you use is running code you cannot see yet, behind a switch, waiting.

#### Two Honest Notes on Cost and Timing

Staging doubled our bill, and I let it stand as an insurance premium. The fuller truth is that staging does not have to run at production size all day. The software versions must match exactly, always; the hardware can be scaled down to a fraction overnight and sized back up for a load test. We eventually did that and cut the premium by two thirds. If the choice is a small staging environment or no staging environment, take the small one.

And the pipeline reduced the number of fires. It did nothing about who was awake to fight one. The forty seconds happened at 12:40 PM with the whole team at their desks, which is the only reason it was forty seconds and not four hours. We adopted the oldest rule in operations after that: deploy in the morning, with people around, and never on a Friday evening. A deploy that goes out at 6 PM on a Friday is a bet that nothing will go wrong until Monday, and the house always wins that one.

One more note on timing, because the next chapters will quietly change the scenery. Shortly after this, the seed round closed and brought with it $100,000 of AWS credits, and over a few weekends the whole stack, staging included, moved from DigitalOcean's Bangalore Droplets to AWS Mumbai, using the same pg_dump and scp method as Chapter 3, one machine at a time. Nothing about the architecture changed; the Droplets became EC2 instances and Spaces became S3, which is why later chapters say EC2 and S3 without ceremony.

## Chapter 6: Key Takeaways

- **Every outage you cause yourself is a process failure first and a code failure second. Build the net before the next engineer joins.**
- **Three environments, always: development on the laptop, staging as an exact mirror of production, production. Code never skips a stage.**
- **Staging must match production in hardware size, every software version and the full architecture. Any difference is a place a bug can hide until opening night.**
- **Never load real customer data into staging. Dump production nightly, scramble every name, contact and amount, keep every row. Scale without PII.**
- **Minimum pipeline: pull request, human review, automated tests, deploy to staging, manual QA on staging, then production. Each step catches the class of bug the previous one cannot.**
- **Schema changes lock tables. CREATE INDEX blocks writes for the whole build; use CREATE INDEX CONCURRENTLY. Set lock_timeout so a migration fails fast instead of queueing the whole site behind it.**
- **Old and new code run together during every rolling deploy. Use expand/contract: add, dual-write, backfill in batches, switch reads, then drop. Never rename or remove in the same deploy that stops using something.**
- **Rollback must be one command and under a minute: keep previous releases on disk and flip a symlink. A deploy whose migration is not backward-compatible has no rollback.**
- **Configuration lives in the environment, never in the repository. If your git history leaked tomorrow, it should unlock nothing.**
- **Test where a wrong answer costs money, plus assertNumQueries on hot pages: the cheapest performance test there is, and it catches N+1 before staging.**
- **Deploy is not release. Ship behind a flag, turn it on for yourself, then 1%, then everyone; turning it off is faster than any rollback.**

## Chapter 7: The Need for Speed: Caching with Redis

We had survived the wars of stability. The architecture was resilient, the deployment process was professional, and the seller count had crossed a million, a number that had sounded like a joke a few months earlier. The next problem was quieter than a crash and, for an e-commerce platform, just as deadly. It was no longer about whether a store was up. It was about how fast.

### The gavranmisal.com Complaint

The call came from one of our star sellers, the owner of gavranmisal.com, a hugely popular eatery in Pune and one of our earliest adopters: a big, complex menu, dozens of categories, and a flood of traffic. A perfect success story, and he was unhappy.

*A note on that domain: the store has since moved on, and at the time of writing gavranmisal.com redirects somewhere unrelated. The name stays in this book because it is the one in our logs; do not go looking for the misal there.*

"My customers say the store takes five or six seconds to load," he told Suumit. "They're patient, but not that patient. People are leaving before they see the menu. This is costing me business."

I pulled up the dashboards expecting strain. Nothing. Load balancer spreading traffic evenly, app servers under 30 percent CPU, the read replica relaxed. Every graph said healthy. The user's reality was six seconds. When the graphs and the users disagree, the users are right and the graphs are measuring the wrong thing.

#### 114 Queries

The Django Debug Toolbar shows you everything that happens during one page load. We loaded the gavranmisal.com store with it on, and the number hit us like a brick: **114 separate SELECT queries** to render one page. Store details, then theme settings, then every category, then the products of each category, one by one, for every single visitor.

Each query was fast, 5 to 10 milliseconds. Together they were not.

> 114 queries × 10 ms = 1,140 ms

Over a second of pure database time, plus the network hop for each one, plus rendering: six seconds. Death by a hundred cuts.

And the menu did not change. It was edited once or twice a day. We were rebuilding it from scratch, 114 queries at a time, for every one of the thousands of customers who opened it every hour, and getting the identical answer every time.

#### The Principle of Caching

Ask someone what 135 × 782 is and they reach for a calculator: 105,570, after a few seconds of effort. Ask again five seconds later and they just say it. The answer was stored somewhere faster than the calculator. That is a **cache**, and the rule for when to use one is three conditions:

- the operation is **expensive**,
- it is **requested often**,
- and it returns the **same result** each time.

Do the work once, keep the result somewhere fast, and serve it from there until it changes. Our store pages met all three conditions perfectly. We needed a short-term memory for the application, and the tool for that is **Redis**.

### The Whiteboard

#### What Redis Is

Redis is an open-source, **in-memory key-value store**, and both halves of that matter.

**In-memory.** PostgreSQL keeps its data on disk, a library: vast, permanent, organised, and every lookup is a walk to a shelf. Redis keeps everything in RAM, a whiteboard beside your desk: glance and you have it. Reading from RAM is on the order of a thousand times faster than reading from a fast SSD. The price is that RAM is expensive and volatile; reboot the server and the whiteboard is blank. For a cache, where everything can be recomputed from the library, that is exactly the right trade.

**Key-value.** No tables, no SQL. A key (a string like `store_catalog:gavranmisal`) and a value (a string, a number, or, for us, a block of JSON). `GET key`, `SET key value`. The simplicity is where the speed comes from.

#### Read-Through Caching

We pre-assembled each store's entire page data into one JSON object and stored it under one key. The application logic became the pattern called **read-through**:

```
def get_store_catalog(store_slug):
    key = f"store_catalog:{store_slug}"
    cached = redis_client.get(key)
    if cached:                                 # cache hit
        return json.loads(cached)
    data = build_catalog_from_database(store_slug)  # cache miss: the 114 queries
    redis_client.set(key, json.dumps(data), ex=3600)
    return data
```

![Figure 7.1: Read-through caching. On a hit the storefront gets the catalog JSON from Redis and never touches Postgres, and the page returns in about 200 ms; on a miss it runs the 114 queries, writes the result back with a one-hour TTL, and the visitor waits six seconds.](figures/fig-7-1.svg)


The first visitor after a deploy pays for the miss: the server does the 114 queries and writes the JSON into Redis. Every visitor for the next hour hits, and their request never touches PostgreSQL at all. Six seconds became under 200 milliseconds.

#### Stale Cache

Then the owner of gavranmisal.com changed a dish from ₹150 to ₹120. The write went to the primary correctly. Redis still held the old catalog, and for up to an hour every customer saw a fast, confident, wrong price. We had built a system that was lightning quick and occasionally lied.

How do you tell the whiteboard to erase itself the instant the library changes? That is **cache invalidation**, one of the two famously hard problems in computer science.

### The Art of Forgetting

#### The Flawed First Idea: A Shorter Leash

The obvious fix is to shrink the **TTL** (time-to-live) from an hour to a minute. Stale for sixty seconds at most. Tempting, and a terrible trade.

A cache is measured by its **hit rate**, the share of requests served from memory. With a one-hour TTL a busy store has one miss and then thousands of hits: over 99 percent. With a one-minute TTL every popular store misses every minute, so the application rebuilds the catalog sixty times an hour instead of once, and the load we had just lifted off the replica comes straight back. Turning the main water supply off and on every minute to stop a drip.

We did not want the cache to expire. We wanted to kill it on command, the moment the data changed.

#### Event-Driven Invalidation with LISTEN/NOTIFY

The feature we had chosen Postgres for in Chapter 2, and never used, was about to earn its keep. PostgreSQL can announce its own changes.

1.  **A trigger** on the `products` table fires on every `INSERT`, `UPDATE` or `DELETE`, like a motion sensor on the vault door.
2.  The trigger runs **`NOTIFY product_changes, '<store_id>'`**, a broadcast on a named channel with the affected store in the payload.
3.  A tiny standalone service, the **Cache Invalidator**, holds a connection to the database and does nothing but **`LISTEN product_changes`**.

End to end: Priya changes a necklace price in store 456 → the `UPDATE` hits the primary → the trigger fires → `NOTIFY` carries "456" → the Invalidator receives it and issues one command to Redis, `DEL store_catalog:store-456`. Her next page load misses the cache, rebuilds from the database with the right price, and writes the fresh copy back. Stale for milliseconds, not an hour, and the hit rate stays above 99 percent.

The ghost of old data, this time, was exorcised at the source.

### The Stampede

The invalidator worked beautifully for about three weeks. Then Gavran Misal ran a lunch offer.

At 12:30 on a Saturday the owner changed the price on his two most popular items, the trigger fired, the invalidator deleted `store_catalog:gavranmisal` from Redis, and the Pune lunch rush, several hundred people a second with the store open on their phones, all hit the cache at once and all missed. Every one of those requests did what the read-through code told it to do: go to the database, run the 114 queries, build the JSON, write it back. Three hundred concurrent rebuilds of the same catalog. Thirty-four thousand queries in a few seconds against a replica that normally saw a few hundred. The replica's CPU went vertical, every other store on the platform slowed down behind the queue, and Gavran Misal's own page, the one everyone was waiting for, took eleven seconds to appear because three hundred copies of it were being built in parallel.

Then one of them finished, wrote the key, and the next request hit. Eleven seconds of chaos, and then calm, and the dashboards looking as if nothing had happened.

This has a name. It is a **cache stampede**, sometimes called the thundering herd, and it is the price of read-through caching: the pattern assumes that a miss is rare and cheap, and on a hot key the opposite is true. A miss on a hot key is simultaneous, massive and expensive, and it is *caused* by the very invalidation we had just built. The more popular a store, the more dangerous it was to change its price.

#### Four Ways to Stop a Stampede

We used three of these, in this order, and the fourth is the one the big platforms use.

**1. A lock, so only one request rebuilds.** On a miss, before rebuilding, try to acquire a short lock in Redis: `SET lock:store_catalog:gavranmisal 1 NX EX 10`. `NX` means the command succeeds only if the key does not already exist, so exactly one request wins. The winner rebuilds and writes the catalog. The other 299 lose the lock, wait a few hundred milliseconds, and read the cache again, where the catalog now is. One rebuild instead of three hundred. This alone took the lunch-rush stampede from eleven seconds to about one.

**2. Serve stale while you refresh.** The losers in version 1 still wait. Better: do not delete the catalog on a price change; mark it stale. Keep the old JSON in the cache, let every request serve it instantly, and have the first request that notices the stale flag rebuild in the background and swap the new one in. For a few hundred milliseconds customers see a price that is a few hundred milliseconds old, which nobody can perceive, and nobody waits. This pattern is called **stale-while-revalidate**, and once you have seen it you notice that every CDN on earth does it.

**3. Have the invalidator refresh instead of delete.** The invalidator knew exactly which store had changed, and it was already connected to the database. Instead of `DEL`, it rebuilt the catalog itself and `SET` the fresh JSON, so from the storefront's point of view the key was never missing at all. This is **write-through** for the hot path, driven by the database's own notifications, and it is what we ran for popular stores. The cost is that the invalidator does real work, so it needs to be sized and, as Chapter 9 will show, it needs to be reliable in a way our first version was not.

**4. Jitter the expiry.** The version of the stampede that needs no price change: a deploy restarts Redis, or a thousand keys were all set at the same moment an hour ago and all expire together. Add a random 10 to 20 percent to every TTL, so keys that were born together die apart. One line, and it removes a whole class of synchronised misses.

![Figure 7.2: The cache stampede. Without a lock, 300 simultaneous misses on a deleted key become 300 rebuilds against the replica; with a SET NX lock, one request rebuilds and the other 299 wait and read the cache.](figures/fig-7-2.svg)


The lesson underneath all four: **invalidation is not free, and the cost lands at the worst moment.** A cache that is 99.9 percent hits is a cache that is one deleted key away from sending its entire load to the database in a single second. Design the miss path as carefully as the hit path, because the miss path is the one that runs during the flash sale.

### Running Redis in Production

Redis is simple to start and has a short list of ways to hurt you. We found most of them.

#### How Much Can You Cache?

A store catalog serialised to JSON was 50 to 300 kilobytes, depending on the menu. We had a million stores. The arithmetic says a complete cache is 50 to 300 gigabytes of RAM, which is not a cache, it is a second database made of the most expensive memory money can buy.

So you do not cache everything. You cache what is hot and let the rest fall out, and Redis does that for you if you tell it two things in `redis.conf`:

    maxmemory 8gb
    maxmemory-policy allkeys-lru

The first is the ceiling. The second says that when the ceiling is reached, evict the **least recently used** key to make room. The result is that Redis holds, at any moment, the stores people are actually looking at, and a kirana store that gets three visits a week is rebuilt on those three visits and otherwise costs nothing. Our 8GB held a few tens of thousands of catalogs and served well over 99 percent of all storefront requests, because traffic to stores, like traffic to everything, follows a power law: a few thousand stores take most of the hits.

Before we set `maxmemory`, Redis grew until the operating system's OOM killer, the same one from Chapter 1, killed it. It is the default. Set the ceiling on day one.

#### What Not to Cache

The rule we wrote on the wall was: **cache what is the same for everyone, never what is specific to someone.**

- Store catalogs, themes, product pages, category lists: shared by every visitor to that store. Cache.
- A customer's cart, their order history, a seller's dashboard numbers: specific to one person, read once, changed often. Do not cache; or if you must, with a key that includes the user and a TTL of seconds.
- Anything involving money in flight: an order being placed, a payment status. Never. The database is the only place that is allowed to be right about money.

The second rule was about **key names**. Every key carried a version prefix, `v3:store_catalog:gavranmisal`. When a deploy changed the shape of the JSON, we bumped the version and every old key was instantly orphaned, to be evicted by LRU at its leisure. Invalidating a million keys by changing one constant is a trick worth more than it looks.

#### Persistence, and Why We Turned It Off

Redis can write its memory to disk, as periodic snapshots (RDB) or an append-only log of every write (AOF), so that a restart does not lose the data. For a database that is essential. For a cache it is a trap. Every byte in our Redis could be rebuilt from Postgres, so persistence bought us nothing on a normal day and cost us disk I/O and, with AOF, a measurable slice of write latency. We turned it off.

What a restart *does* do to a cache is empty it, and an empty cache in front of a million stores is a stampede of everything at once: every request a miss, every miss a rebuild. The first time Redis restarted under real traffic, the database took a minute of load it had never seen before. After that, a restart was preceded by a **warm-up**: a script that walked the few thousand hottest store slugs and requested each one, so the cache was full of the stores that mattered before any customer found it empty.

#### When Redis Dies

One Redis, on one machine, and every storefront request asked it first. We had built another single point of failure, and this one was worse than the load balancer's, because it was not obvious. If the Redis box went away, what did the application do?

The first version did the wrong thing: it waited. The Redis client's default connect timeout was several seconds, every request spent those seconds waiting for a server that was not there, Gunicorn's workers filled with waiting requests, and the site went down because the *cache* was down. A cache is supposed to make things faster. Ours had made "down" a thing that could happen to it.

The fix was two rules that later chapters will generalise. First, **a cache miss must never be slower than no cache**: the Redis client got a connect timeout of 50 milliseconds and a read timeout of 100, so a dead Redis cost a tenth of a second and then the request went to the database as if the cache did not exist. Second, **degraded is not down**: the storefront kept a flag, `cache_available`, that flipped off after a few consecutive Redis failures and skipped the cache entirely for thirty seconds before trying again. The site ran slower on the database alone, which was the whole site before Redis arrived, and that was fine. This is a **circuit breaker**, in its simplest form; the search service in Chapter 11 uses the same idea. Eventually Redis got a replica and Sentinel to fail over to it, but the rule came first and mattered more: the day your cache dies should be a slow day, not an outage.

#### The Whiteboard Grows Other Jobs

Once there is a very fast shared memory in the architecture, everything wants to use it, and most of it should. Within a few months Redis also held: Django's sessions, moved out of the database so a login check did not cost a disk read; the OTP attempt counters, so that a phone number could not request a hundred codes a minute; rate limits per IP on the order endpoint; the short locks from Four Ways to Stop a Stampede; and a handful of counters, like live visitors per store, that would have been absurd to write to Postgres a thousand times a second. The same rule applied to all of it: if Redis vanished, each of those had to fail safe. A lost session means a login prompt. A lost rate-limit counter means one minute of generosity. Nothing that lived only in Redis was allowed to be something we could not afford to lose.

#### Measuring the Cache

A cache you cannot measure is a cache you cannot trust. Redis tells you everything with one command, `INFO stats`, and two numbers from it, `keyspace_hits` and `keyspace_misses`, give you the hit rate. We graphed it per minute, and the graph became one of the three we looked at every morning. A healthy storefront cache sat above 99 percent. A dip to 97 meant a deploy had bumped the key version and the cache was refilling. A dip to 80 meant something was wrong, usually a bug that had made keys unique per visitor by accident, so that nothing ever hit. And we graphed the thing that mattered to Gavran Misal: storefront time-to-first-byte at the median and the 99th percentile. Six seconds became 200 milliseconds the day the cache shipped. The 99th percentile became the number that told us about stampedes before the sellers did.

## Chapter 7: Key Takeaways

- **Count queries per page before you buy hardware. 114 fast queries at 10 ms each is a 1.1-second page; the fix is architecture, not CPU.**
- **Cache anything that is expensive, requested often, and returns the same result. Store pages, catalogs and rendered fragments qualify; anything per-user usually does not.**
- **Redis serves from RAM, roughly a thousand times faster than SSD. Treat it as disposable: every byte must be recomputable from the database.**
- **Read-through caching is the default pattern: check cache, on miss compute, write back with a TTL. One line of code decides your hit rate.**
- **Shortening the TTL is not invalidation. A 1-minute TTL on a hot key multiplies database load 60× and still serves stale data for a minute.**
- **Invalidate on write, not on time. A Postgres trigger plus LISTEN/NOTIFY and a listener that DELs the key gives millisecond freshness with a 99%+ hit rate.**
- **A hot key that expires or is deleted causes a stampede: every concurrent request misses and rebuilds at once. Use a SET NX lock so one request rebuilds, serve stale while revalidating, or have the invalidator refresh instead of delete.**
- **Set maxmemory and allkeys-lru on day one. Without a ceiling Redis grows until the OOM killer takes it; with one it keeps the hot set and evicts the rest.**
- **Cache what is the same for everyone; never cache per-user data or money in flight. Prefix every key with a version so a deploy can orphan the whole cache by changing one constant.**
- **Turn persistence off for a pure cache, and warm the hottest keys before a restart takes traffic. An empty cache under load is a stampede of everything.**
- **A cache outage must degrade, not fail: 50 ms connect timeout, 100 ms read timeout, and a circuit that skips Redis after consecutive failures. Slow is acceptable; down because the cache is down is not.**
- **Graph keyspace_hits / (hits + misses) per minute and storefront p99 latency. Hit rate under 97% after a deploy means something made keys unique by accident.**

## Chapter 8: Breaking the Monolith: Our First Microservice

We had conquered the major beasts of infrastructure scaling. Our servers could handle traffic, our database could handle reads, and our deployment process was safe. We had a professional engineering team, a resilient architecture, and a product that millions of people used. For the first time, it felt like we were in control.

But the nature of scale is that the bottleneck always moves. We had optimized our machines, but we had forgotten to optimize our organization. As our team grew, our single, monolithic codebase, which had been our greatest asset for speed in the beginning, was becoming our greatest liability.

The next fire wasn't started by a traffic spike. It was started by our own team, a self-inflicted wound born from the chaos of too many people trying to work in the same small kitchen.

### The Civil War

Our engineering team had grown to about ten people. We split them into two small "squads" to focus on different parts of the business. The "Growth" squad focused on the seller experience - onboarding, dashboards, and product management. The "Operations" squad focused on the nuts and bolts - payments, logistics, and order fulfillment.

It seemed like a logical split. The problem was that both squads were still working on the same, single monolithic Django application. Their code was completely intertwined.

One afternoon, the Operations squad was working on a new integration with a logistics partner. To do this, they needed to add a few new fields to our Order model in the database, like tracking_id and shipping_provider. At the same time, the Growth squad was working on a feature to allow sellers to offer discounts, which also required changes to the Order model to include a discount_code field.

Both teams worked in parallel. Both tested their features on the staging server. Everything looked fine. The logistics feature was approved first and deployed to production. An hour later, the discounts feature was also approved and deployed.

And then, chaos.

Our payment processing webhook, the critical endpoint that confirms a customer's payment has been successful, started failing for every single order. Money was being charged to customers, but the orders weren't being marked as "Paid" in our system. From a seller's perspective, orders were just vanishing after payment.

Suumit's call was immediate. This wasn't about a slow website; this was about losing our users' money. This was a five-alarm fire.

We dove into the logs. The error was cryptic. It was failing deep inside the payment confirmation logic. After a frantic half-hour of debugging, we found the cause. In the process of adding the discount_code field, the Growth squad's code had slightly changed how an Order object was saved. The logistics squad's earlier change had made an assumption about the old way of saving. The two perfectly functional, independently tested features were completely incompatible. When they were deployed together on production, they created a critical bug that no one had anticipated.

It was a civil war inside our own codebase. Two friendly teams, working towards the same goal, had accidentally sabotaged each other.

#### The Bottleneck Was the Codebase

After we reverted the changes and calmed the storm, we held a serious post-mortem. It was clear that our problem wasn't the servers, the database, or the deployment pipeline. The pipeline had worked perfectly; it had deployed exactly what we told it to.

The bottleneck was the **monolith itself**.

Our application had become a giant, tangled web of dependencies. The code for payments was tightly coupled to the code for orders, which was tightly coupled to logistics, sellers, and products. It was impossible for a developer to make a change in one area without having to understand its potential impact on the entire system.

Our developer velocity - the speed at which we could safely ship new features - had plummeted. Every new feature required more meetings, more coordination, and more fear of breaking something unrelated. We were spending more time managing the complexity of the monolith than we were building for our customers. The kitchen had become too crowded.

I want to be fair to the monolith, because the post-mortem produced two fixes that had nothing to do with architecture and that we should have had already. First, **code ownership**: a `CODEOWNERS` file that made a change to `orders/` require a review from someone on the Operations squad, no matter who wrote it, so that two teams could no longer alter the same model in the same week without talking. Second, **integration tests on the merged branch**, not just on each pull request: both features had passed their own tests in isolation, and nothing had ever run them together until production did. A pipeline that tests `main` after every merge would have caught the civil war in staging. We did both within the week. They helped. They did not change the fact that ten people were editing one `Order` model, and that number was about to be twenty.

#### Monolith or Microservices

This crisis forced us to confront a major architectural decision. It was time to consider breaking up the monolith into **microservices**.

**The Monolith: One Giant Restaurant** As we've discussed, a monolith is a single application that does everything.

- **Analogy:** It's a single, massive restaurant. It has one huge kitchen that makes everything: Italian pasta, Mexican tacos, and Chinese noodles. There's one head chef who oversees everything.
- **Pros (The Early Days):** It's simple to start. Everyone is in the same kitchen, communication is easy, and you can serve your first customers quickly.
- **Cons (Our Current Reality):** As you get popular, the kitchen becomes chaotic. The pasta chef has to wait for the taco chef to finish using the stove. A change to the noodle recipe might accidentally use up all the salt needed for the pasta sauce. Hiring a new specialist chef is hard because they need to learn the entire, massive menu. This is exactly what we were experiencing.

**Microservices: A Food Court of Specialized Stalls** A microservice architecture breaks a large application into a collection of smaller, independent services.

- **Analogy:** It's a food court. Instead of one giant restaurant, you have a separate, independent stall for each type of cuisine. There's a pizza stall, a taco stall, and a noodle stall. Each stall has its own small kitchen, its own specialized chefs, and its own ingredients.
- **Pros:**
  - **Team Autonomy:** The pizza team can change their menu, experiment with new ovens, and operate completely independently of the taco team. They can deploy updates multiple times a day without any risk of breaking the noodle stall.
  - **Specialized Technology:** The noodle stall can use a special high-powered wok (a different programming language or database) that is perfect for their needs, while the pizza stall uses a traditional brick oven.
  - **Fault Isolation:** If the taco stall has a fire in its kitchen, it shuts down. But the pizza and noodle stalls keep running perfectly fine. The entire food court doesn't go down.
- **Cons:** It's much more complex to set up and manage. How do the stalls coordinate an order for a customer who wants both a taco and a pizza? You now have to worry about network communication, service discovery, and distributed data - problems that simply don't exist in a monolith.

The choice was clear. The pain of the monolith had become greater than the pain of moving to microservices. We had to start breaking it apart. We had to plan our first incision.

### Planning the First Incision

We had made the terrifying, necessary decision to start breaking up our monolith. It felt like standing in front of a giant, complex machine that we had built with our own hands, knowing we now had to take it apart while it was still running.

Where do you even begin?

A surgeon doesn't just start cutting randomly. They spend hours studying X-rays and planning their first incision. That first cut is the most critical; it sets the stage for the rest of the operation. We needed a plan. We needed to choose our first microservice, the first piece we would carefully carve away from the main body of the application.

Choosing your first microservice is one of the most important decisions you'll make in this journey. If you choose a piece that is too complex or too tangled, the entire operation can fail, leaving you with a mess that is far worse than the monolith you started with.

#### How to Choose Your First Microservice

After much debate and research, we established a set of criteria for our first candidate. This is a playbook anyone can use.

**Criterion 1: Low Business Criticality** Your first attempt at building, deploying, and managing a microservice will be a learning experience. You will make mistakes. It's far better to make those mistakes on a part of your application that won't destroy your business if it goes down for an hour.

- **Analogy:** You don't learn to cook by preparing the main course for a state dinner. You start by making the salad. If you mess up the salad, it's not great, but the main dinner isn't ruined.
- **For Dukaan:** This immediately ruled out critical, complex domains like Payments or Orders. A bug in the payment service could mean losing our users' money, which is an existential threat. That was not the place to experiment.

**Criterion 2: Few and Clear Dependencies** A "dependency" is any connection or communication a service has with other parts of the system. You want to choose a piece of your application that is as self-contained as possible.

- **Analogy:** Think of the monolith as a giant, tangled ball of yarn. You don't want to start by trying to pull out a single thread from the very center; you'll just make the knot tighter. You want to find a loose thread hanging off the edge and start unraveling from there.
- **For Dukaan:** We analyzed our code. The Orders service was a tangled nightmare; it depended on Users, Products, Payments, and Logistics. But other parts were more isolated.

**Criterion 3: A Clear and Bounded Domain** The service you choose should have a single, well-defined purpose. You should be able to describe what it does in one simple sentence. This is what software architects call a "bounded context."

- **Analogy:** In our food court, "Pizza Stall" is a perfect bounded context. You know exactly what it does. "Miscellaneous Food Stall" is a terrible one.

#### Our Decision: The Storefront Service

After evaluating our entire monolith against these criteria, one candidate emerged as the perfect choice for our first incision: the **Storefront**.

The Storefront is the public-facing part of a seller's shop - the page that customers actually visit to browse products. Let's see how it stacked up against our rules:

- **Low-ish Business Criticality:** This might sound counter-intuitive, but it was true. If the Storefront service went down, customers couldn't *view* stores. This is obviously bad, but it was not catastrophic. Sellers could still log in to their dashboards, manage products, and see their existing orders. Crucially, no data or money would be lost. We could still process payments for orders already initiated. It was the salad, not the main course.
- **Few Dependencies:** The Storefront was almost entirely a "read-only" service. Its main job was to fetch product and store information from our database (specifically, the read replica we built in Chapter 5) and display it prettily. It had very few dependencies on the complex "write" logic of the rest of the monolith, like order processing or payment confirmation. It was a thread hanging off the edge of the yarn ball.
- **Clear Domain:** Its purpose was crystal clear: "Display a public, read-only catalog of a seller's products." That's it. A perfect bounded context.

There was one more massive advantage. The Storefront had a completely different **scaling profile** from the rest of the application. The seller dashboard might get thousands of visits a day, but a popular store's page could get *millions*. By carving it out, we could scale it independently. We could have a fleet of 20 powerful servers for the Storefront service, while keeping a smaller, more efficient fleet of 3 servers for the seller dashboard, saving us a huge amount of money.

The plan was set. We would perform surgery. We would carefully extract all the code, templates, and logic related to the public storefront and re-build it as a brand new, completely independent application: the storefront-service.

#### What the First Microservice Actually Looked Like

The word microservice conjures a different language, a different database and a team of its own. Ours was none of those, and I think the honest version is more useful than the textbook one.

The storefront-service was a small **Flask** application. Still Python, because the team knew Python and the point was isolation, not novelty. Flask rather than Django because the storefront needed almost nothing Django provides: no admin, no forms, no ORM-driven writes, just read some rows, render a template, return HTML fast. A Flask app with a handful of routes, a Redis client and a database connection started in a tenth of the time, used a quarter of the memory per worker, and had no code path that could write to the database at all. You cannot accidentally corrupt an order from a service that has no `INSERT` in it.

And it read from **the same PostgreSQL database** as the monolith. Specifically from the read replica, through the same catalog cache from Chapter 7. There was no storefront database. Two codebases, one schema.

![Figure 8.1: Before and after the first incision. The Flask storefront-service is split out beside the Django core-api, but both still read the same PostgreSQL database: the shared-database stage.](figures/fig-8-1.svg)


That is the **shared-database stage** of breaking a monolith, and every book will tell you it is a sin. It is. If the monolith renames a column, the storefront breaks with no compiler, no test and no warning, because nothing in the storefront's repository knows the column exists. The schema has become an API that nobody wrote down. We lived with this for a long time, with two rules: the storefront only ever *read*, and every migration in the monolith was reviewed with the question "does the storefront touch this table?" The proper fix, giving the storefront its own copy of the data fed by events, is exactly what Chapter 9 builds, and the reason it had to be built.

Between the two services there was also, for the first time, a real **API contract**: a small set of internal HTTP endpoints on the monolith that the storefront called for the few things it could not read directly, checking whether a store was suspended, recording a page view, and later creating an order. Those endpoints were versioned (`/internal/v1/...`), documented in a README that both teams could edit, and changed only by adding, never by removing. It was the first time we had written down how two parts of Dukaan were allowed to talk to each other, and the discipline of it outlasted the Flask app.

There is a name for what you get if you skip that discipline: the **distributed monolith**. Ten services that all share one database, call each other synchronously for everything, and must all be deployed together because none of them works without the others. It has every cost of microservices, the network, the operational load, the debugging across machines, and none of the benefits, because nothing is actually independent. We flirted with it. The two rules above, read-only sharing and additive contracts, are what kept us on the right side of the line.

#### Two Buildings, One Conversation

The moment we made this decision, a new class of problem that we had never faced before appeared.

As long as we had a monolith, communication was easy. If the order logic needed to get the price of a product, it would just call a getProductPrice() function. It was a direct, internal conversation within the same application.

But now, we were going to have two separate applications. The old monolith (which we now called the core-api) and the new storefront-service. They were two separate buildings. What happens when a seller logs into the core-api and updates a product's price? How does the completely separate storefront-service find out about this change?

They can't just call a function anymore. They need a way to talk to each other over a network. We needed to define a contract, a formal API (Application Programming Interface), that would allow our services to communicate.

Our food court needed a shared language. The pizza stall needed a formal way to tell the central warehouse what ingredients it needed, and the warehouse needed a way to tell the stall about price changes. We had just entered the complex world of distributed systems.

### The Strangler Fig Pattern

We had a plan. We knew which part of the monolith we wanted to carve out - the Storefront. But how do you perform surgery on a living patient without killing them? A "big bang" rewrite, where you shut everything down for months to rebuild it, was out of the question. A startup that isn't shipping is a dead startup.

We needed a strategy to replace the old system piece by piece, gradually and safely, while the rest of the application continued to run. For this, we turned to a beautiful and powerful architectural pattern named after a force of nature: the **Strangler Fig Pattern**.

In the rainforest, a strangler fig is a vine that begins its life on an old, established tree. It starts small, sending down roots around the host tree's trunk. Over years, these roots grow thicker and stronger, creating a new, powerful lattice structure that completely envelops the old tree. Eventually, the host tree inside can die and rot away, leaving behind the strong, healthy, and perfectly formed structure of the strangler fig.

This is a perfect metaphor for replacing a legacy system.

- **Don't rewrite the monolith all at once.**
- Instead, identify one piece of functionality (a branch of the old tree).
- Build a new, independent microservice for it (plant a new vine).
- Put a "router" or "proxy" in front of the old monolith. This router is the key.
- Initially, the router just passes all traffic to the old monolith.
- Then, you configure the router to intercept calls to the specific functionality you've rebuilt and redirect that traffic to your new microservice. You can do this gradually - first for internal users, then for 1% of real users, then 10%, and so on.
- Once 100% of the traffic for that feature is being served by the new service, the old code inside the monolith is effectively dead. It's no longer being used.
- You can now safely delete that old code, making the monolith a little bit smaller.
- Repeat the process for the next piece of functionality.

Over months or years, the new microservices (the fig vine) grow stronger and take over more and more of the monolith's responsibilities, until the old monolith has either shrunk to a manageable size or disappeared entirely.

#### Nginx as the Strangler

Once again, our trusty tool Nginx was perfect for the job. We were already using it as a load balancer. We could enhance its configuration to also act as this intelligent router.

We built our new, standalone storefront-service. It was a lean, fast application whose only job was to render store pages. Then, we updated the Nginx configuration on our load balancer with some new logic:

```nginx
# A simplified version of our "Strangler" config
# Define our new storefront microservice
upstream storefront_service {
  server 10.132.8.12; # IP of the new service
}

# Define our old monolith
upstream monolith_service {
  server 10.132.2.31;
  server 10.132.4.55;
}

# This is the strangler logic. By default, send traffic to the old monolith.
# But if the visitor has our special testing cookie, pick the new service instead.
map $cookie_use_new_storefront $storefront_target {
  default monolith_service;
  "true"  storefront_service;
}

server {
  listen 80;
  server_name mydukaan.io;

  # Store pages live at mydukaan.io/<slug>. Anything that is not the
  # dashboard, the API or the admin is a store, and goes to whichever
  # service the map above picked for this visitor.
  location ~ ^/(?!dashboard|api|admin|static|media)[a-z0-9-]+/?$ {
    proxy_pass http://$storefront_target;
    # ... other proxy settings
  }

  # Everything else still goes to the old monolith.
  location / {
    proxy_pass http://monolith_service;
    # ... other proxy settings
  }
}
```

This configuration gave us precise control. We could now give the use_new_storefront=true cookie to our internal team. We could browse the site and test the new service on live production traffic without any real users seeing it. This is the feature flag from Chapter 6, implemented one layer down, at the proxy, where it can switch between whole applications rather than branches of code.

Once we were confident, the cookie gave way to a percentage. Nginx has a directive for exactly this, `split_clients`, which hashes something stable about the visitor and assigns them to a bucket:

```nginx
split_clients "${remote_addr}${http_user_agent}" $storefront_target {
  10%     storefront_service;
  *       monolith_service;
}
```

Ten percent of visitors, chosen consistently so that the same person did not flip between old and new on every refresh, hit the Flask app. We watched error rates and latency side by side on two dashboards for a day. Then 50 percent. Then `*` went to `storefront_service` and the monolith's storefront code, several thousand lines of templates and views, was deleted in a single pull request that nobody was sad about.

![Figure 8.2: The strangler at the proxy. Nginx split_clients hashes each visitor and sends a consistent 10 percent to the new Flask storefront while the monolith keeps the rest.](figures/fig-8-2.svg)


Three things made the cut-over survivable that the pattern description does not mention. The two services rendered **byte-identical HTML** for the same store, which we verified with a script that fetched a thousand store pages through each path and diffed them, because a visual difference would have been a support ticket and a functional one a lost sale. The storefront-service carried **the same cache keys** as the monolith, so the 10 percent did not stampede the database with misses on a cold cache of its own. And the rollout percentage lived in Nginx, not in a deploy, so going from 50 percent back to zero was a one-line change and a reload, in seconds, which we needed exactly once.

The first surgery was a success. The storefront-service was live, it was fast, and we had a proven, safe pattern for slowly strangling our monolith.

#### Pandora's Box

We had successfully carved out a simple, read-only service. But in doing so, we had unleashed a host of new, complex problems that we had been shielded from in our simple monolithic world.

The communication for the storefront was easy. When a seller in the monolith updated a product, we could have the monolith's code also update the storefront's database or send a message to its cache. It was mostly a one-way street.

But what happens when we extract a more complex service, like Orders?

- How does the new order-service talk to the user-service to verify a customer's details?
- How does it talk to the payment-service to confirm a transaction?
- How do you handle a situation where a customer's payment succeeds in the payment-service, but the order-service crashes before it can create the order? This is a **distributed transaction**, and it is one of the hardest problems in software engineering. How do you keep your data consistent across multiple, independent services?

Our simple point-to-point communication methods wouldn't work. We had just opened Pandora's box. We were no longer just application developers; we were now forced to become distributed systems engineers.

### What We Did About Pandora's Box

I have left that question open for a chapter and a half and I owe you the answer, because it is the question every team asks after the first service is carved out, and the textbook answers are mostly wrong for a company our size.

#### Distributed Transactions, and How to Not Have Them

The textbook answer is **two-phase commit**: a coordinator asks every service "can you commit?", waits for all of them to say yes, then tells them all to commit. It gives you a transaction across services. It also gives you a coordinator that is a single point of failure, locks held across network calls, and a system that stops entirely when one participant is slow. Almost nobody runs it in a web application, and we did not either.

The second textbook answer is the **saga**: break the transaction into steps, each a local transaction in one service, and for each step write a **compensating action** that undoes it. Create the order; charge the card; if the charge fails, cancel the order. Sagas work and large systems run on them, but every step now needs an undo, and some things cannot be undone (you cannot un-send an SMS), so the design gets complicated fast.

Our answer was the one I would give any team with fewer than a hundred engineers: **do not distribute the transaction.** Keep everything that must be consistent together inside one service with one database, where an ordinary `BEGIN ... COMMIT` does the job, and split out only the things that can tolerate being a little behind.

That is why Orders and Payments were never separated. They stayed in the monolith, which we started calling `core-api`, sharing one PostgreSQL primary, with the single transaction that mattered most in the company, "mark this order paid and reduce this inventory", living inside one database where it could not half-succeed. Around that core we split off the things that were read-heavy or stateless or slow: the storefront, search indexing, notifications, image processing, later the certificate service in Chapter 18. The monolith did not disappear. It shrank to the part that needed to be a monolith, and the word for that is a **modular monolith** with services around it, and it is what most successful companies you can name actually run, whatever their conference talks say.

#### The Payment Webhook, Done Properly

The one distributed problem we could not avoid was the one in the question: the payment gateway is a different company, on a different network, and the money moves there. "Payment succeeded in the gateway but we crashed before recording it" is not a thought experiment; it happened in the civil war at the start of this chapter. Three rules made it a non-event.

1.  **Create the order before the payment, in a `pending` state.** The order row, with its items and total, exists in our database before the customer is sent to pay. The payment can then only ever change its status. If we crash, there is a pending order to find, not a payment with no order.
2.  **Make the webhook idempotent.** The gateway calls our webhook when a payment completes, and gateways retry: on a timeout, on a 500, sometimes for no reason at all. We will receive the same "payment X succeeded" two, three, five times. The handler looks up the gateway's payment ID, and if an order is already marked paid with that ID it returns 200 and does nothing. The second delivery, and the fifth, are harmless. An idempotent webhook is the single most important property of any payment integration, and it is a `SELECT` and an `if`.
3.  **Reconcile.** Every fifteen minutes a job asked the gateway's API for every payment it had completed in the last hour and compared the list to our orders. A paid payment with a pending order was marked paid; a pending order older than an hour with no payment was expired and its inventory released. Webhooks are a notification, not a source of truth. The reconciliation job is what made us honest when a webhook never arrived, which, a few times a week, one did not.

Those three rules are a saga with one step and one compensation, if you want the vocabulary. In practice they are what every e-commerce team ends up with, and the civil-war bug that started this chapter could not have survived them: a webhook that failed to mark an order paid would have been caught by the next reconciliation run, fifteen minutes later, with no money lost and no customer wondering where their order went.

#### The Outbox, and the Door to Chapter 9

One problem survived all of that. When `core-api` committed "order paid", other things had to happen: the seller's app had to be notified, the search index had to update, the storefront's cache for that store had to be refreshed. Each of those lived in another service now. The naive code committed the database transaction and then called the other services, and the naive code has a hole in it: if the process dies between the commit and the calls, the order is paid and nobody is ever told.

The fix is the **transactional outbox**. Inside the same database transaction that marks the order paid, insert a row into an `outbox` table describing the event. One transaction, so either both happen or neither. A separate process reads the outbox and publishes each event to the other services, deleting the row once it is confirmed sent. The event cannot be lost, because it was committed with the data it describes; the worst case is that it is sent twice, which the idempotent consumers from rule 2 absorb.

We did not build that process ourselves, in the end. We found that someone had built a far better version of it that reads the database's own transaction log instead of an outbox table, and feeds a distributed log that every service could subscribe to. The flaky little LISTEN/NOTIFY listener from Chapter 7 was about to be replaced by something that could keep the promise it had only been making. That is Chapter 9.

## Chapter 8: Key Takeaways

- **Two features that pass their own tests can fail together. Run the integration suite on main after every merge, and use CODEOWNERS so a shared model cannot be changed by two teams without a shared review.**
- **Pick the first service to extract by three tests: low blast radius if it dies, few dependencies, one-sentence purpose. A read-only, high-traffic path like the storefront passes all three and scales independently.**
- **The first microservice usually shares the monolith's database. Survive that stage with two rules: it only reads, and every monolith migration is reviewed for the tables it touches.**
- **Internal APIs are contracts: version them, document them, change them only by adding. Services that share a schema and call each other for everything are a distributed monolith, the worst of both worlds.**
- **Strangler Fig at the proxy: route by cookie for internal testing, then split_clients for a consistent 10% / 50% / 100%, with the percentage in Nginx so rollback is a reload. Verify byte-identical output before the first percent.**
- **Do not distribute transactions. Keep orders, payments and inventory in one service on one database; split out what can be eventually consistent. A modular monolith with services around it is what most real systems are.**
- **A payment webhook must be idempotent and must not be the source of truth: create the order pending first, dedupe on the gateway's payment ID, and reconcile against the gateway's API on a schedule.**
- **Publish events from the same transaction that changes the data (transactional outbox or CDC), or an event will eventually be lost between the commit and the send.**

## Chapter 9: The Unbreakable Promise: Data Consistency with Kafka

We had done it. We had performed our first successful surgery on the monolith. Our new, independent storefront-service was live, fast, and scaling beautifully. The Strangler Fig Pattern had given us a safe, repeatable process for the future. For a brief moment, it felt like we had unlocked the secret to managing our growing complexity.

But in the world of distributed systems, solving one problem often reveals a deeper, more fundamental one lurking beneath. Our services were now separate entities, living in different buildings. The simple telephone line we had set up between them - our clever but fragile cache invalidation system - was about to snap under the first real sign of pressure, showing us that communication is not just a feature, but the very foundation of a microservices architecture.

### The Flaky Listener

Life with our first microservice was good. The storefront team could deploy changes without fear of breaking the payment system, and the core API team was happy to have the massive storefront traffic handled by a separate fleet of servers. The separation was working.

The linchpin holding our data consistency together was the small, standalone Python script we had built in Chapter 7: the "Cache Invalidator." This single script was connected to our master database, constantly LISTENing for NOTIFY messages. When a product price changed, it would hear the message and dutifully delete the correct entry from Redis.

For a few weeks, it worked flawlessly. But then, the glitches started.

One afternoon, a seller called support, frustrated. "I've been trying to run a flash sale for the last hour! I keep changing the price of my main product, but my customers are all seeing the old price. I'm losing all the momentum!"

We jumped into the server logs. We checked the Cache Invalidator script. It had crashed. A temporary network hiccup between the script and the database had caused the connection to drop, and the script hadn't automatically recovered. It had been silently dead for over an hour. During that time, every single product update made by our sellers had failed to invalidate the cache. Our stores were filled with stale data.

We restarted the script, and the problem was solved, but the damage was done. We had a **single point of failure**.

#### A System Built on a Prayer

The incident exposed the fundamental weakness of our event-driven system. The LISTEN/NOTIFY mechanism was a clever feature of Postgres, but it was not a robust, production-grade messaging system.

- **It Was Fragile:** As we discovered, if our listener service crashed or disconnected, any messages sent by the database during that downtime were lost forever. There was no persistence. The database just shouts the message into the void; if no one is listening, the message disappears.
- **It Didn't Scale:** The system was designed for one-to-one communication. But what if we needed more services to react to a product update? What if a new search-service also needed to know when a product's details changed so it could update its search index? We would have to build another, separate listener script, adding more complexity and another point of failure.
- **It Lacked Insight:** We had no way of knowing if a message had been successfully processed. Did the listener receive it? Did it successfully delete the Redis key? We were flying blind.

Our system was built on the hope that a single, fragile script would stay online forever. This was not engineering; it was prayer.

We realized we needed to replace our simple telephone line with a full-blown, industrial-strength postal service. We needed a system that could guarantee message delivery, allow multiple recipients, and keep a record of every message sent. We needed a real **message bus**.

### The Postal Service vs. The Newspaper

We knew we needed a message bus, a reliable way to send information from one service to another. But as we started researching, we realized there were two fundamentally different philosophies for how to build such a system: the traditional **Message Queue** and the more modern **Distributed Log**.

Choosing between them was a critical decision that would shape the future of our entire architecture.

#### A Queue or a Log

This is a crucial concept in modern system design, so let's break it down.

**1. The Message Queue (e.g., RabbitMQ): The Postal Service**

A traditional message queue works like a post office or a shared to-do list.

- **Analogy:** A producer (like our main app) writes a letter ("invalidate the cache for store 456") and drops it in a specific mailbox (the queue). A single, dedicated worker (a consumer, like our Cache Invalidator) is assigned to that mailbox. The worker picks up the letter, performs the task, and then **throws the letter away**. The message is processed, and then it's gone forever.

This model is great for distributing tasks. It guarantees that a specific job will be done by one worker. But its key characteristic is that the message is **ephemeral**. Once consumed, it's gone.

**2. The Distributed Log (e.g., Apache Kafka): The Newspaper**

A distributed log like Apache Kafka works on a completely different principle. It's not a post office; it's a newspaper publisher.

- **Analogy:** A producer (our main app) is a journalist. When a product price changes, the journalist writes a short article: "Price changed for store 456." They don't send it to a specific person; they publish it in a specific section of the newspaper, let's say the **product_updates** section (this is the **Topic** in Kafka).
- Now, multiple independent subscribers can read this newspaper. The Cache Invalidator service subscribes to the product_updates section. A new Search Indexer service can also subscribe to the same section to update its search results. An Analytics service can also subscribe to track pricing trends.
- Crucially, when the Cache Invalidator reads the article, the article is **not removed** from the newspaper. It remains there for other subscribers to read. The newspaper itself is a durable, permanent record of everything that has happened.

This was the lightbulb moment for us. Our problem wasn't just about telling one service to invalidate a cache. We were starting to see a future where many different parts of our system would need to react to the same events. When an order is placed, we need to:

- Tell the shipping service to prepare for fulfillment.
- Tell the notification service to send an email to the customer.
- Tell the analytics service to update the daily sales numbers.

The newspaper (Kafka) model was a perfect fit for this one-to-many communication pattern. Its **durability** (the newspaper doesn't get destroyed after being read) gave us the reliability we craved. If our Cache Invalidator crashed, the product_updates articles would just pile up safely in the newspaper. When the service came back online, it could just pick up the newspaper and start reading from where it left off, without missing a single update.

We had found our solution. We were going to build Dukaan's central nervous system on Apache Kafka.

#### Producers, Topics, Partitions, Offsets

We ripped out the fragile LISTEN/NOTIFY system and began integrating Kafka. To do that, we had to understand its core components.

- **Producers:** A producer is any application that writes data to a Kafka topic. For us, the primary producer was our main monolith. When a seller updated a product, the monolith would now also produce a small, structured message to Kafka.
- **Topics:** A topic is a named category or feed to which messages are published. We started with one, product_updates, but quickly realized we could create topics for every important event in our system: orders_placed, new_users_registered, shipments_updated, etc. These topics became the official, recorded history of our business.
- **Consumers:** A consumer is any application that subscribes to one or more topics and processes the messages. Our new, improved Cache Invalidator service was our first consumer. It subscribed to the product_updates topic. A key feature of Kafka is the **consumer group**, which allows you to have multiple instances of a service (like two Cache Invalidator scripts) reading from a topic in parallel for scalability and fault tolerance.
- **Brokers:** A broker is a single Kafka server. A Kafka cluster is made up of multiple brokers working together. This is what makes it so resilient. If one broker server fails, the others keep the newspaper publishing without interruption.
- **Partitions:** Each topic is split into partitions, and a partition is the unit of everything in Kafka: it lives on one broker (with copies on others), it is read by one consumer in a group at a time, and it is the only place ordering is guaranteed. Messages with the same **key** always land in the same partition, so we keyed every product event by `store_id`. Every change to Gavran Misal's catalog is in one partition, in the order it happened; a price change can never overtake the product creation it depends on. Changes to two different stores may interleave across partitions, which is fine, because nothing depends on their relative order.
- **Offsets:** Each consumer group remembers, per partition, the position of the last message it processed. That number is the whole of Kafka's delivery guarantee. A consumer that crashes restarts from its last committed offset and re-reads anything it had not confirmed, which means **at least once** delivery: you will occasionally see a message twice, and never miss one. Every consumer we wrote had to be safe to run twice on the same event. `DEL` on a cache key is; so is "rebuild the catalog for store 456"; "send the seller an SMS" is not, and needed a dedup table.

We had chosen our new foundation. The next step was the implementation: to officially retire our flaky listener and make our monolith a full-time journalist, publishing every important event to our new, indestructible, central newspaper.

### The Implementation and the New Reality

We had our new blueprint. We were going to replace our flimsy telephone line with a robust, central nervous system powered by Apache Kafka. The next step was the actual surgery: ripping out the old, fragile listener and wiring our entire application into this new, powerful message bus.

#### The Cluster, Twice, and the Pipeline

#### Step 1: Setting up the Kafka Cluster, Twice

Kafka is a complex, distributed system, and in 2021 we did not want to become Kafka experts before we had used it for anything. So the first cluster was **Confluent Cloud**, the managed service from the company founded by Kafka's original authors. It was the right call for that month: a production cluster in under an hour, backups and failover and monitoring handled by someone else, and the whole team learning the tool instead of keeping it alive.

It was also, by August 2021, costing us about **$2,200 a month** at list price, and growing with every topic we added. That is when the sales calls started. The proposal that arrived was a **$150,000 commitment over five years** in exchange for a 25 percent discount on the rate card; or $44,000 a year on a single-year term, with a 5 percent uplift every renewal. The follow-ups came every few days through August, each with a new reason the discount required a signature that month: a campaign ending, a director's conditional approval, a free training seat worth $1,800. The arithmetic the salesman offered was that the commitment would bring us from $2,200 a month to $1,650.

I read it on my phone and replied in one line: not an immediate priority right now. Then I went to our lead backend engineer, Dipen, and asked him a question that would turn out to define how we built infrastructure for the rest of the company's life: how hard would it be to run this ourselves?

The honest answer was: harder than the brochure says, and much easier than the vendor wants you to believe. Three weeks later we had our own cluster. Three brokers on our own machines, one per availability zone, with every topic replicated to all three (`replication.factor=3`) and a write acknowledged only once two copies had it (`min.insync.replicas=2`), so that losing any one broker lost no data and stopped no writes. ZooKeeper alongside it, because Kafka still needed it then. The machines cost a few hundred dollars a month. Dipen's three weeks cost more than that, once, and then it was ours, with no rate card and no renewal uplift and no August deadlines.

We did not know it yet, but we had just had the whole argument of Chapter 20 in miniature. A managed service is the right way to *start* with something complicated. The moment it becomes a line item that grows with your success and a five-year contract to make it grow slower, the question is no longer convenience versus effort. It is whether the thing is core to how you run, and if it is, you learn it.

#### Step 2: The Magic of Change Data Capture (CDC) with Debezium

Now, how would we get our monolith to publish articles to our new newspaper?

The naive approach would be to go through our entire Django codebase and sprinkle kafka_producer.send() commands everywhere. After every product.save(), we'd add a line to send a Kafka message. This would have been a nightmare. It would clutter our code, and a developer could easily forget to add it in a new feature, leading to data inconsistency.

![Figure 9.1: The dual-write hole. The database commit succeeds, the process dies before the Kafka send, and the cache and search index are never told.](figures/fig-9-1.svg)


Instead, we used a magical tool called **Debezium**.

Debezium is an open-source **Change Data Capture (CDC)** platform. To understand what it does, let's go back to our library analogy.

- **The Problem:** How do you know when a change has been made to the master manuscript in the vault? You could ask the author to shout "I've made a change!" every time they write something, but they might forget.
- **The Debezium Solution:** Debezium is like a high-tech scanner placed directly over the master manuscript. It doesn't watch the author; it watches the manuscript itself. It reads the ink as it dries. The moment a single word is added, changed, or erased in the database's transaction log (the WAL), Debezium sees it, captures the exact change, formats it into a perfect message, and produces it to the correct Kafka topic.

This was revolutionary for us. Our monolith application **didn't even need to know that Kafka existed**. We made zero changes to our application's write logic. We just kept saving data to our PostgreSQL database as we always had. Debezium worked in the background, completely independently, watching the database's WAL and faithfully publishing every single change to our Kafka topics. This completely decoupled our application from our messaging system. It was cleaner, more reliable, and impossible for a developer to forget.

It is also the better half of the transactional outbox from Chapter 8. The outbox pattern has you write an event row in the same transaction as your data and run a relay to publish it. CDC skips the outbox table: the WAL *is* the outbox, written by Postgres itself, for every transaction, whether the developer remembered or not. The event is committed with the data by construction. The trade is that the events are shaped like your tables rather than like your business ("row in `products` changed" rather than "flash sale started"), so the consumers do a little more interpreting. For cache invalidation and search indexing, which only care that a row changed, that is no cost at all. For the handful of events that needed business meaning, the order lifecycle mostly, we kept a small outbox table that Debezium also captured, and got both.

![Figure 9.2: The transactional outbox with CDC. The order row and the outbox row commit in one transaction; Debezium reads the WAL and publishes to a Kafka topic that each consumer group reads at its own offset.](figures/fig-9-2.svg)


Two mechanics matter for anyone wiring this up. Debezium needs a **logical replication slot** on the primary, like the replicas in Chapter 5, which means the same warning applies: if Debezium falls behind or dies, the primary retains WAL for it, and a dead connector for a week can fill the primary's disk. We alerted on slot lag for exactly that reason. And the first run performs a **snapshot**, reading every existing row into the topic before it starts streaming changes, which on our catalog took about an hour and produced the first version of something we came to rely on: a topic that contained the entire current state of every product.

#### Step 3: Rewriting the Consumer

The final step was to upgrade our Cache Invalidator service. This was simple. We removed all the old, complex code for connecting directly to Postgres and listening for notifications. We replaced it with a standard, battle-tested Kafka consumer library.

The new service simply subscribed to the product_updates topic (which was now being reliably populated by Debezium). When a message came in, it read the `store_id` from the payload and, for hot stores, rebuilt the catalog and `SET` it, the stampede-proof refresh from Chapter 7; for the long tail, a plain `DEL`. Thanks to consumer groups, we ran three instances of it, one per partition set. If one crashed, Kafka reassigned its partitions to the other two within seconds, and when it came back it resumed from its committed offset. The flash sale that opened this chapter could not happen again: a dead invalidator now meant a growing **consumer lag** and an alert, not an hour of silent staleness.

Consumer lag, the number of messages a group has not yet processed, became the new replication lag: the one metric that told us whether the downstream world was keeping up with the database. We graphed it per consumer group and alerted at a few thousand messages or thirty seconds, whichever came first.

Then two properties of the log paid for the whole migration on their own. **Retention**: we kept seven days of every topic, so when a bug in the invalidator had been silently mishandling a class of events for two days, the fix was to deploy the corrected consumer and reset its offset two days back. It re-read the history and repaired every affected key in twenty minutes. You cannot do that with a message queue; the messages are gone. And **log compaction**: for the product topics we told Kafka to keep, forever, at least the latest message for every key. The topic became a complete, current snapshot of every product in the system, readable from the beginning by any new consumer. When the search service arrives in Chapter 11, it will build its entire index by reading that topic from offset zero, without a single query to the database.

#### The New Blueprint

Our data consistency architecture was now robust, scalable, and elegant. The flow was completely different.

**Monolith App -\> Master DB (WAL) -\> Debezium -\> Kafka Topic -\> Consumer Service(s) -\> Redis**

The application writes to the database, and the rest of the system reacts to that event, with Kafka and Debezium acting as the indestructible transport layer.

#### Operational Complexity

We had solved our data consistency problem. Our architecture diagram had a new, big, stateful box in the middle of it, and we had chosen to run that box ourselves. Here is what that actually meant, because the chapter would be dishonest if it stopped at "Dipen learned Kafka."

### Running Kafka Ourselves

**Disk is the thing that kills a self-hosted Kafka.** Retention is a promise to keep bytes, and bytes live on broker disks. The sizing arithmetic is simple and everyone skips it: events per day, times average message size, times retention days, times replication factor. Ours, in the first year, was a few million events a day at about a kilobyte each with Debezium's schema envelope, seven days, three copies: around 50 to 100GB across the cluster, growing with the business. We skipped the arithmetic once. A topic with a verbose payload and no size limit filled a broker's disk on a Sunday, the broker stopped accepting writes, producers backed up, and Debezium's replication slot began holding WAL on the primary. Chapter 5's warning, arriving via a different door. After that, disk usage per broker had an alert at 70 percent and every topic had an explicit `retention.bytes` as well as `retention.ms`.

**Monitoring has three numbers that matter.** `UnderReplicatedPartitions`, which should be zero and is the first sign a broker is sick; consumer lag per group, which is whether anyone downstream is drowning; and request latency at the 99th percentile on the brokers, which is whether the disks are keeping up. We exported them with the standard JMX exporter into the same Grafana as everything else, and for the first year those three graphs, plus disk, were the entire Kafka dashboard. They were enough.

**Rolling restarts are a skill.** A Kafka upgrade or a config change means restarting brokers one at a time, waiting for each to rejoin and for under-replicated partitions to return to zero before touching the next, with `min.insync.replicas=2` guaranteeing that writes continue throughout. The first time Dipen did it, it took an afternoon and a written checklist. By the fifth it was a script. ZooKeeper went away in a later version in favour of Kafka's own consensus (KRaft), which removed one of the two things we had to keep alive.

**Schemas drift.** Debezium emitted JSON with the table schema embedded in every message, which is verbose but self-describing; when a column was added in the monolith, consumers saw the new field and ignored it. We considered Avro with a schema registry, which is the grown-up answer and what Confluent would have sold us, and decided the JSON envelope's cost in bytes was cheaper than another stateful service to run. That is still true at our scale. It stops being true somewhere north of ours.

**The cost, honestly.** Against the Confluent figures above, our three brokers cost a few hundred dollars a month in machines. Against that, three weeks of a senior engineer to build it, and afterwards perhaps a day a month of his attention: the Sunday disk incident, two upgrades, the occasional partition rebalance. Over the following years the cluster grew with the business and the bill did not, in the way a managed bill would have. More importantly, when Chapter 20 arrives and we leave the cloud entirely, Kafka comes with us unchanged, because it was already ours. Every managed service we would have signed a five-year commitment for is a service we would have had to migrate away from, or keep paying for from a data center it no longer lived near.

That is the trade, stated plainly: a managed service converts an engineer's time into a monthly bill that scales with your success. Self-hosting converts a monthly bill into an engineer's time that scales with your incidents. Early, take the bill. The moment the bill has a rate card and a renewal uplift and a deadline, do the arithmetic, and remember that the engineer's time also buys you an engineer who understands the thing your company runs on.

## Chapter 9: Key Takeaways

- **LISTEN/NOTIFY is a signal, not a message bus: no persistence, one listener, no record. A notification sent while the listener is down is gone. Use it for hints, never for anything you cannot afford to miss.**
- **A distributed log keeps every message after it is read; a queue deletes it. The log gives you many independent consumers, replay after a bug, and a durable history of what happened.**
- **Partitions are the unit of ordering. Key events by the entity whose order matters (store_id) so every change to one store is read in sequence; accept interleaving across entities.**
- **Kafka is at-least-once. Every consumer must be idempotent: deleting or rebuilding a cache key is safe to repeat, sending an SMS is not and needs a dedup store.**
- **Change Data Capture (Debezium on the WAL) publishes every committed change without the application knowing Kafka exists. Watch its replication slot: a dead connector holds WAL on your primary.**
- **Consumer lag is the new replication lag. Graph it per group and alert on it; a silent consumer is the failure mode this chapter exists to prevent.**
- **Log compaction turns a topic into the current state of every key. A new service can build itself from offset zero without touching the database.**
- **Self-hosted Kafka dies by disk: size retention as events × bytes × days × replication, set retention.bytes on every topic, alert at 70%. Monitor under-replicated partitions, consumer lag and p99 request latency.**
- **Start complex infrastructure on a managed service; the day it comes with a rate card, a renewal uplift and a multi-year commitment, do the arithmetic. We replaced $2,200 a month with three brokers and three weeks of one engineer.**

## Chapter 10: The Shipping Container Revolution: An Introduction to Docker

Our architecture was becoming powerful. We had a fleet of auto-scaling web servers, a fault-tolerant database, and a central nervous system with Kafka ensuring data flowed reliably between our services. We had the blueprints for a modern, scalable tech company.

But on the ground, day-to-day, things were still messy. A new kind of friction was slowing us down, a chaos born not from system crashes, but from tiny, maddening inconsistencies. At the same time, our monthly bill from AWS was climbing to a level that was making Suumit nervous. We had built a powerful engine, but it was inefficient and prone to human error.

This chapter is about how we solved these problems by adopting a technology that revolutionized not just our company, but the entire tech industry: **containers**.

### The Two-Headed Dragon

We were fighting a two-headed dragon. One head was a beast of inconsistency that tormented our developers. The other was a beast of inefficiency that was quietly eating our money.

**Head \#1: "But it works on my machine!"**

Our development team was growing. We had backend developers, frontend developers, and data engineers, all working on different features. One of our sharpest new engineers, let's call her Anjali, was tasked with building a feature to generate PDF invoices for sellers.

She found a great Python library, WeasyPrint, that turns HTML and CSS into a PDF, which made the process easy. She installed it on her Macbook, wrote the code, and tested it thoroughly. The invoices generated were beautiful and pixel-perfect. "It works perfectly!" she declared, and after a successful code review, her feature was deployed to our staging environment.

An hour later, a bug report came in. The PDFs on staging were a mess. The text was misaligned, and the formatting was completely broken.

Anjali was baffled. She pulled down the exact same code from staging and ran it on her laptop. The PDFs were perfect. She pushed it back to staging. They were broken. This led to the single most frustrating sentence in a developer's vocabulary:

**"I don't understand... it works on my machine!"**

After hours of painful debugging, we found the cause. WeasyPrint does not draw text itself; it leans on the operating system's text-rendering libraries (Pango and Cairo) and whatever fonts are installed. Anjali's Macbook had a full set of system fonts. The Ubuntu servers in staging had the bare minimum, and no Devanagari font at all, so every invoice for a store with a Hindi name fell back to boxes and misaligned the layout. The library was identical. The machine underneath it was not.

This "environment drift" was happening all the time. A developer might be using Python 3.9.6 while the servers were on 3.9.2. Another might have a newer version of a specific library. Each tiny difference was a landmine waiting to explode, wasting countless hours in debugging and creating a huge amount of friction between "dev" and "ops."

**Head \#2: The Spiraling AWS Bill**

At the same time, Suumit called me for our weekly budget review. He sounded worried.

"Subhash, I'm looking at the AWS bill. It's huge. It says we're running twenty application servers. But when I look at our traffic graphs, most of the time, only half of them are busy. What are the other ten doing?"

He was right. Our horizontal scaling was working, but it was incredibly inefficient. Each server was a full virtual machine (an EC2 instance) with its own operating system, taking up a chunk of RAM and CPU just to exist. We ran our application processes on top of that. To be safe, we would only run one or two of our services on each machine, to avoid them interfering with each other.

The result was a fleet of chronically underutilized servers. Server A might be using 20% of its CPU, and Server B might be at 30%, but we couldn't easily combine their workloads. We were paying for the whole car, even if we were only using one seat. The inefficiency was costing us thousands of dollars every month.

#### Inconsistency and Inefficiency

The two heads of the dragon were fueled by the same core problem: the way we were packaging and running our software.

- **Inconsistency:** Our code behaved differently on a developer's laptop than it did on the server because the underlying environments were different.
- **Inefficiency:** Our servers were like large, half-empty houses. We were paying for the whole house but only living in one room, because we were afraid the occupants of different rooms might conflict.

We needed a way to package our code and all its dependencies into a single, consistent, and isolated box. We needed a way to run many of these small, isolated boxes on a single large server without them interfering with each other. We needed the software equivalent of the standardized shipping container. We needed **Docker**.

### The Magic Box

We were facing two distinct problems - inconsistent environments and inefficient servers - but we had a hunch they could both be slain by a single, powerful new weapon. We started reading blog posts and watching conference talks, and one name kept coming up again and again: **Docker**.

We didn't grasp it at first. It sounded abstract and complex. But then we came across an analogy that made everything click into place, an analogy that is the key to understanding the container revolution.

#### The Shipping Container

Before the 1960s, shipping goods overseas was a chaotic nightmare. A ship's cargo hold would be a messy jumble of different-sized barrels, sacks, crates, and boxes. Loading and unloading was a slow, manual, and incredibly expensive process. Goods would often get lost, damaged, or stolen.

Then came the invention of the standardized shipping container. This simple metal box changed the world. It didn't matter if you were shipping bananas, electronics, or cars; everything went into the same-sized box. These identical boxes could be stacked, moved, and transported by cranes, trains, and trucks with incredible efficiency. The crane operator doesn't need to know or care what's inside the box; they just need to know how to move the box.

**Docker is the standardized shipping container for software.**

Before Docker, our application was like that chaotic cargo hold. To run it on a server, we had to manually install the right version of Python, the right system libraries, the right application code, and a dozen other dependencies. Every server was slightly different, just like every barrel and crate was a different shape.

Docker allowed us to package our entire application: the code, the specific version of Python, all the required libraries, and even the necessary parts of the operating system - into a single, neat, standardized box called a **container**.

Now, we could pick up that container and run it on any server that had Docker installed - Anjali's Macbook, our staging server, our production server - and it would work in the exact same way, every single time. The "it works on my machine" problem was solved forever. The container *was* the machine.

#### Dockerfile, Image, Container

To work with Docker, you only need to understand three core concepts:

- **The Dockerfile (The Blueprint):** A Dockerfile is a simple, plain text file that contains the step-by-step instructions for building your container image. It's like the instruction manual from IKEA.
  - Step 1: Start with a basic operating system (e.g., Ubuntu 20.04).
  - Step 2: Install Python version 3.9.6.
  - Step 3: Copy our application code into the container.
  - Step 4: Run the command 'pip install -r requirements.txt' to install all our dependencies.
  - Step 5: Define the command that should be run when the container starts.
- **The Image (The Flat-packed Box):** When you run the docker build command using a Dockerfile, Docker executes those instructions and creates an **Image**. An image is the final, packaged, ready-to-ship but currently inactive box. It's the flat-packed IKEA bookshelf box, containing all the pieces, screws, and instructions, ready to be assembled.
- **The Container (The Assembled Bookshelf):** When you run the docker run command on an image, you create a **Container**. A container is a live, running instance of an image. It's the fully assembled bookshelf, now in your living room, holding your books. The magic is that you can create hundreds of identical, isolated containers from the same, single image.

#### Virtual Machines and Containers

"Wait," you might be thinking, "this sounds a lot like a Virtual Machine." It's a common point of confusion, but the difference between them is the key to understanding the efficiency gains.

**Virtual Machines (VMs) are like Houses.** A VM emulates a complete physical computer, including the hardware. Each VM needs to run its own full copy of a guest operating system.

- **Analogy:** If your physical server is a plot of land, a VM is a complete, self-contained **house**. It has its own heavy foundation, its own walls, its own plumbing, and its own electrical system (the guest OS). You then put your application (your furniture) inside that house. It's very isolated, but building an entire house just to furnish one room is incredibly heavy and wasteful.

**Containers are like Apartments.** A container doesn't emulate the hardware. It virtualizes the operating system. All containers on a host machine share the host's OS kernel.

- **Analogy:** If your server is a plot of land, Docker is an **apartment building**. All the apartments share the same main foundation and plumbing (the host OS kernel), which is much more efficient. But each apartment has its own locked door, its own walls, and its own furniture and decorations (the application and its dependencies). The apartments are lightweight and completely isolated from each other.

Because containers are so much lighter than VMs, they start up in seconds instead of minutes. And, most importantly for our spiraling AWS bill, you can pack many, many more apartments into one building than you can fit entire houses on the same plot of land. This is called **density**.

![Figure 10.1: Virtual machines and containers. Every VM carries its own guest OS above the hypervisor; containers share the host kernel, and the missing layer is the density.](figures/fig-10-1.svg)


We could now take one of our large servers and, instead of running just one or two application processes on it, we could run 10, 20, or even 50 isolated containers. This would allow us to use the server's CPU and RAM to its fullest potential, drastically reducing the number of servers we needed and slashing our costs.

We understood the theory. The shipping container was the future. Now it was time to start packing our first box.

### Packing Our First Box

The theory behind Docker was a revelation. It promised to solve both of our nagging problems: the inconsistency that plagued our developers and the inefficiency that was draining our bank account. It was time to move from theory to practice. It was time to write our first Dockerfile and pack our first application into a standardized container.

#### Our First Dockerfile

We decided to containerize our most critical application first: the Python/Django monolith. A Dockerfile is just a plain text file named Dockerfile that lives alongside your code. It's a recipe for building your image. Ours looked something like this:

```
# Step 1: Start from an official, trusted base image.
# We're using a specific version of Python on a lean version of Debian (a Linux OS).
FROM python:3.9-slim

# Set an environment variable so logs are written immediately, not buffered.
ENV PYTHONUNBUFFERED 1

# Set the working directory inside the container. All subsequent commands
# will run from here.
WORKDIR /app

# Copy the file that lists all our Python dependencies into the container.
COPY requirements.txt .

# Step 2: Install all the dependencies.
# This step gets "cached" by Docker. If requirements.txt doesn't change,

# Docker won't re-run this, making future builds much faster.
RUN pip install --no-cache-dir -r requirements.txt

# Step 3: Copy our actual application code into the container.
COPY . .

# Step 4: Define the command to run when the container starts.
# This command starts our Gunicorn application server.

CMD ["gunicorn", "--bind", "0.0.0.0:8000", "dukaan.wsgi:application"]
```

This simple file was our blueprint. It was a perfect, repeatable, and version-controlled definition of our application's environment. There was no more ambiguity. The exact version of Python and the exact list of dependencies were now codified.

#### The New Workflow: Shipping Images, Not Code

Docker completely changed our development and deployment pipeline.

- **The Old Way:** A developer would write code on their laptop, which had its own unique environment. They'd push the code to GitHub. Our servers would then pull that code and try to run it in *their* own unique environment. This gap between environments was where the bugs lived.
- **The New Way:** The workflow was now centered around the image.
  - A developer writes code and the Dockerfile.
  - On their own laptop, they build the image by running `docker build .`. This creates a packaged, self-contained box.
  - They test the feature by running the *exact same image* as a container on their laptop: `docker run <image_name>`. If it works here, we have a very high degree of confidence it will work everywhere.
  - Instead of just pushing the code, they now push the built **image** to a central **Container Registry** (like Docker Hub or Amazon ECR). A registry is a warehouse for your container images.
  - Our Staging and Production servers no longer pull code from GitHub. They pull the pre-built, pre-tested image from the registry and run it.

The fundamental shift was this: **we stopped shipping code and started shipping images.** The environment was now bundled with the application. The "it works on my machine" problem was dead. If it worked in the container on a developer's laptop, it would work in the exact same container on a production server.

#### Slashing Costs

The second, and equally dramatic, impact was on our server bill. We immediately started treating our servers as generic "container hosts." We could now take one of our larger EC2 instances and use it to run containers for multiple, completely isolated services. On a single machine, we could have:

- Five containers running our main Django monolith.
- Ten containers for the high-traffic storefront-service.
- Two containers for our cache-invalidator service.
- Three containers for a new image-resizer service.

All of these containers ran on the same host machine, sharing the OS kernel but completely isolated from each other. Our server utilization skyrocketed. We were no longer paying for twenty half-empty houses; we were paying for five fully-occupied apartment buildings. We were able to reduce our application server fleet by over 60%, and the cost savings were immediate and immense.

### Packing the Box Properly

The Dockerfile above is the one in every tutorial, and it is the one we shipped first. Within a month we had rewritten it four times, and each rewrite was a lesson that the tutorial leaves out. Here they are, in the order they cost us something.

#### The Image Is Too Big

Our first image was **1.1 gigabytes**. The full `python:3.9` base alone is close to 900MB, because it is a complete Debian with compilers, documentation and every build tool Python might ever need. Every deploy pulled a gigabyte onto every host. Every new host spent two minutes downloading before it could serve a request, which, in Chapter 14, is going to be the difference between surviving a traffic spike and not.

Three changes took it to **210MB**:

- **A slim base.** `python:3.9-slim` is the same Python on a Debian stripped to essentials, about 120MB. (Alpine is smaller still, at 50MB, and we tried it and retreated: Alpine uses the musl C library instead of glibc, Python's prebuilt binary wheels do not exist for it, and `pip install` falls back to compiling psycopg2 and Pillow from source on every build. Twenty minutes of compilation to save 70MB is a bad trade for a Python application. Slim Debian is the right answer for Python; Alpine is the right answer for Go.)
- **A multi-stage build.** Installing `psycopg2` needs `gcc` and the Postgres development headers. Running it needs only the `libpq5` shared library. A multi-stage Dockerfile does the install in a first stage with the compilers present, then copies only the installed packages into a clean second stage that never had a compiler at all. Smaller, and safer: an attacker who gets into a container with no compiler and no package manager has far less to work with.
- **A `.dockerignore`.** `COPY . .` copies everything in the directory, and "everything" included the `.git` folder (hundreds of megabytes of history), test fixtures, and, the first time, a `.env` file with production credentials in it. An image layer is forever: deleting the file in a later layer does not remove it from the earlier one, and anyone who can pull the image can read it. The `.dockerignore` file lists what must never enter the image, and `.env` and `.git` were its first two lines.

![Figure 10.2: A multi-stage build. The builder stage has gcc and the Postgres headers and is thrown away; only the installed packages are copied into the slim image that ships, 210 MB instead of 1.1 GB.](figures/fig-10-2.svg)


#### What Runs Inside, and As Whom

**One process per container.** The temptation, coming from a world of servers, is to put Nginx, Gunicorn and a cron daemon in one container, supervised by something like `supervisord`, and call it a server in a box. Don't. A container should run one process in the foreground, so that when that process dies the container dies, and whatever is managing containers can see it and react. Nginx got its own container. Scheduled jobs became their own short-lived containers. Gunicorn ran alone, as process 1.

**Fewer workers, more containers.** On a bare server Chapter 3 gave Gunicorn five workers. Inside a container the right number is smaller, two or three, because the unit of scaling is now the container, not the worker, and the orchestrator in Chapter 13 will add containers far more gracefully than Gunicorn adds workers. It also keeps each container's memory footprint small and predictable, which matters for the next point.

**Memory limits, and an old friend.** Docker can cap a container's memory (`--memory 512m`), and we did, so that a leaking service could not take the host down with it. The first time a container hit its cap, it was killed, instantly, with exit code 137, and I recognised the number. It is the OOM killer from Chapter 1, now operating per container through Linux cgroups. The lesson transferred exactly: size the limit to the workers' real footprint plus headroom, and watch for 137 in the exit codes, because a container that keeps restarting with that code is not crashing. It is being executed, just like the Gunicorn workers on the 512MB Droplet. One subtlety bit us for a week: Python inside a container sees the *host's* memory, not the cgroup limit, so anything that sizes itself by "available RAM" sizes itself wrong. Set worker counts and cache sizes explicitly; never let a library guess.

**Not as root.** By default a container's process runs as root, and if an attacker breaks out of the application they are root in the container and one kernel bug away from root on the host. Two lines in the Dockerfile create an unprivileged user and switch to it before `CMD`. There is no reason a Django process should ever be root, in a container or anywhere.

**Logs to stdout.** On a server, Gunicorn wrote to `/var/log/gunicorn.log`. In a container that file lives and dies with the container, and nobody can read it. Twelve-Factor again: a containerised process writes its logs to standard output, and the container runtime collects them, so that every container's logs end up in one place regardless of which host it ran on. Our log line format became JSON that week, one object per line, because the thing collecting them was a machine and not a person.

**A health endpoint.** Every service got a `/healthz` route that returned 200 if the process was up and could reach its database. Docker's `HEALTHCHECK` instruction polled it, and Chapter 13 will turn that one route into the readiness and liveness probes that make zero-downtime deploys actually work.

```
# Stage 1: build dependencies with compilers available
FROM python:3.9-slim AS builder
RUN apt-get update && apt-get install -y --no-install-recommends gcc libpq-dev
COPY requirements.txt .
RUN pip install --prefix=/install --no-cache-dir -r requirements.txt

# Stage 2: the image we actually ship
FROM python:3.9-slim
RUN apt-get update && apt-get install -y --no-install-recommends libpq5 \
    && rm -rf /var/lib/apt/lists/* \
    && useradd --create-home app
COPY --from=builder /install /usr/local
WORKDIR /app
COPY --chown=app:app . .
RUN python manage.py collectstatic --noinput
USER app
ENV PYTHONUNBUFFERED=1
HEALTHCHECK CMD curl -f http://localhost:8000/healthz || exit 1
CMD ["gunicorn", "--workers", "2", "--bind", "0.0.0.0:8000", "--access-logfile", "-", "dukaan.wsgi:application"]
```

The `collectstatic` line is the last lesson: static files (CSS, JavaScript, the storefront's icons) are gathered at build time and baked into the image, so they ship with the exact code that references them and Nginx or the CDN serves them from there. User uploads, the images from Chapter 4, are *not* in the image and never will be; they live in object storage, and the container is as disposable as Chapter 4 said every server must be.

#### Tags, Registries and Never Saying "latest"

Images lived in **Amazon ECR**, a private registry in the same region as our hosts, so pulls were fast and free of egress charges. Two rules about how they were named:

- **Never deploy `:latest`.** `latest` is a moving label, not a version. Two hosts that pull `latest` ten minutes apart can run different code while both believing they are current, and you cannot roll back to "the previous latest" because there is no such thing. Every image we built was tagged with the **git commit SHA** that produced it, `core-api:3f9a2c1`. A deploy named an exact image; a rollback named the previous exact image; and a bug report could be traced to the exact commit by reading the running container's tag.
- **Images are immutable.** A tag, once pushed, was never overwritten. ECR can enforce this, and we turned it on after the one time someone re-pushed a fixed image under the same tag and two hosts spent an afternoon running different code with the same name.

ECR also scanned every pushed image for known vulnerabilities in its OS packages, which is how we learned that the slim Debian base needed rebuilding every few weeks even when our code had not changed. A Dockerfile pins your dependencies; it also freezes their security patches at the moment you built it. We added a weekly rebuild of every image from a fresh base, deployed through the normal pipeline, for exactly that reason.

#### The Numbers Behind "Over 60 Percent"

I said above that the fleet shrank by more than 60 percent, and I should show the arithmetic, because it is the arithmetic that convinced Suumit.

Before containers: twenty EC2 instances, each running one or two services, averaging about 25 percent CPU utilisation, because every service had to have its own machine's worth of headroom for its own spikes. After: eight larger hosts, each running a mix of fifteen to twenty containers from five different services, averaging about 70 percent utilisation, because the spikes of different services rarely coincide and the headroom is shared. Same total compute delivered, less than half the machines, and the monthly bill fell accordingly. The second effect was quieter: a new service no longer meant a new server. It meant a new container on a host that already existed, and the cost of trying something fell to nearly zero.

#### The Orchestra Without a Conductor

We had solved inconsistency and inefficiency, and in doing so we had become the owners of hundreds of containers across a fleet of hosts with nobody to restart, move, roll out or connect them except us. That orchestra needed a conductor, and Chapter 13 is about hiring one: **Kubernetes**.

## Chapter 10: Key Takeaways

- **"Works on my machine" is an environment bug, not a code bug. A container ships the environment with the code, so the image that passed on a laptop is byte-for-byte what runs in production.**
- **Containers share the host kernel; VMs each carry an OS. That is why a host runs fifteen containers where it ran one service, and why our fleet dropped from 20 instances at 25% utilisation to 8 at 70%.**
- **A Python image belongs on slim Debian, not Alpine: musl has no prebuilt wheels and every build compiles psycopg2 and Pillow from source. Multi-stage builds ship libpq5 without gcc.**
- **Copy requirements.txt before the code so the dependency layer caches. Add .dockerignore before the first build; a secret in an image layer cannot be deleted, only abandoned.**
- **One foreground process per container, two or three Gunicorn workers, an unprivileged user, logs to stdout as JSON, a /healthz endpoint. Scheduled jobs are their own short-lived containers.**
- **A container killed with exit code 137 hit its cgroup memory limit: the OOM killer, per container. Python sees the host's RAM, not the limit, so set worker and cache sizes explicitly.**
- **Tag images with the git SHA and make tags immutable. Never deploy :latest; you cannot roll back to "the previous latest."**
- **A pinned image freezes its security patches on build day. Rebuild every image from a fresh base weekly even when the code has not changed.**

## Chapter 11: The Smart Clerk: Building World-Class Search

Our platform was becoming more robust by the day. We had solved stability, conquered scale, and tamed complexity. Our systems were a testament to modern engineering. But a powerful engine is useless if the steering wheel is broken. And for our users, the search bar, one of the most critical tools for e-commerce, was fundamentally broken.

This wasn't a story of servers crashing, but of customer frustration and lost sales. It's the story of how we replaced our "dumb" search bar with an intelligent discovery engine, and in the process, learned that a great platform isn't just about what you build, but how you help your users find it.

### The Frustration of a Broken Search

The problem didn't appear as an alert on our dashboards. It appeared as a frustrated email from one of our fastest-growing sellers. He owned a large online shoe store on Dukaan and was running a major campaign for the Diwali festival sale. His ad traffic was high, but his sales were mysteriously low.

"My customers are complaining," he wrote. "They search for 'running shoes' and get zero results. I have over 200 different kinds of running shoes! They search for 'sneakers' and find nothing. My bestselling product is the 'Nike Air Zoom Pegasus 38 Men's Running Shoe,' but if someone just types 'Nike Pegasus running shoes,' it doesn't show up. This is a disaster. You're losing me money."

Suumit saw the business impact immediately. We dove into our analytics. The data was damning. The conversion rate for users who used our search bar was a fraction of the rate for users who browsed manually. The search bar wasn't helping users find products; it was actively discouraging them and leading them to dead ends.

#### The Dumb Clerk

The root cause was the simple, naive way we had implemented search in our hurry to build the MVP. When a user typed a query, we were running a basic SQL command against our PostgreSQL database that looked something like this:

```
SELECT * FROM products WHERE name ILIKE '%running shoes%';
```

The ILIKE command in Postgres performs a case-insensitive, substring search. It asks the database, "Are the letters 'r-u-n-n-i-n-g- -s-h-o-e-s' present, in that exact order, somewhere inside the product name?"

For a system designed to be a reliable record of transactions, this was a perfectly reasonable query. For a customer trying to find a product, it was a hopelessly "dumb" way to look for things.

- **Analogy:** Our PostgreSQL search was like a very literal, slightly dumb library clerk. If you ask for a book about "American Cars," the clerk will walk down the aisles, look at every single book title, and only pull out the ones that contain the exact phrase "American Cars." They will completely ignore a book titled "The Automobiles of the USA" or "A History of Ford and General Motors." They lack any sense of context or intelligence.

#### Why ILIKE Fails Shoppers

Our "dumb clerk" was failing our users in four critical ways:

- **It Demands Perfection:** It only matches exact substrings in the exact order. A product titled **"Nike Running Shoe for Men"** would not be found by a search for **"Nike shoes for running"**. The words were there, but not in the right order. A search for the plural **"shoes"** would not find a product with the singular **"Shoe"**.
- **It Lacks All Context:** It has no concept of human language. It doesn't know that "sneakers" and "trainers" are synonyms for "running shoes." It doesn't understand that "run," "runs," and "running" are all related (a concept called **stemming**).
- **It's Unforgiving of Typos:** If a user on a mobile phone accidentally typed **"runing shoes"**, the ILIKE query would find no match. There was zero tolerance for human error, a fatal flaw in any user-facing system.
- **It Can't Rank by Relevance:** Even when it did find matches, it returned them in whatever default order the database used (usually by the date they were added). A t-shirt that happened to have "inspired by vintage running shoes" in its long description would be treated with the same importance as the actual best-selling running shoe itself. The most relevant products were buried.

Furthermore, these LIKE '%...%' queries are notoriously slow and inefficient for a database. They can't use standard indexes effectively and often force the database to perform a "full table scan": literally reading the name of every single product to find a match. As our sellers' catalogs grew into the thousands, our search was getting slower and slower, putting unnecessary strain on our read replicas.

We came to a clear conclusion. Our search feature wasn't something we could optimize or improve with a few tweaks. The entire approach was fundamentally wrong for an e-commerce platform. We couldn't train our dumb clerk to be smarter. We had to hire a genius.

### The Genius Clerk

Our old search system was a liability. We couldn't fix it with a few clever SQL tricks; the foundation itself was wrong. We didn't need to retrain our dumb clerk; we needed to fire them and hire a world-renowned, genius research assistant. After a deep dive into the world of search technology, the choice was obvious. We needed **Elasticsearch**.

Before that, in fairness to the librarian, we tried to make Postgres smarter. PostgreSQL has real full-text search built in: a `tsvector` column holding the stemmed words of each product, a GIN index over it, and `ts_rank` for relevance. It is a good deal better than `ILIKE`, it lives in the database you already run, and for a single-language catalogue of a few hundred thousand products it is the right answer, and I would tell most teams to start there. It fell short for us in three places. Typo tolerance needs the separate `pg_trgm` extension and gets slow at our size. Synonyms and per-language analysis are possible but awkward to change without a migration. And relevance tuning, boosting the title over the description, boosting bestsellers, is a hand-rolled formula rather than a feature. We ran it for a few weeks as a stopgap, and it taught us what we actually needed from the thing that replaced it.

Elasticsearch is an open-source, distributed search and analytics engine. It's not a replacement for our PostgreSQL database; it's a highly specialized tool, like a Formula 1 car, designed and built for one purpose: to be blindingly fast and incredibly intelligent at searching through massive amounts of text.

#### The Superpowers of Elasticsearch

To understand why Elasticsearch is so good at e-commerce search, you need to understand its core superpowers.

- **Analogy:** If PostgreSQL is our meticulous, organized librarian who is the guardian of the master record of every book, **Elasticsearch** is the genius, multilingual research assistant who has read every single book and created a massive, cross-referenced index of every concept, keyword, and character. You ask the librarian for a book by its exact title. You ask the research assistant for "books about sad robots in the future," and they instantly give you a perfectly ranked list.

Here's how the genius assistant works its magic:

**Superpower \#1: The Inverted Index (The Speed Secret)** A traditional database, when you search for a word, has to read through every single product description to find matches. Elasticsearch does the opposite. It uses an **inverted index**.

Before you ever search, Elasticsearch reads all your product data and builds a map that looks like a textbook index. It maps every single word to a list of all the products that contain that word.

    "nike" -> [Product 1, Product 5, Product 88]
    "running" -> [Product 1, Product 7, Product 23, Product 88]
    "shoes" -> [Product 1, Product 23, Product 55, Product 88]

![Figure 11.1: An inverted index. Each analysed term maps to the list of documents that contain it, so a query is a few list lookups and an intersection rather than a scan.](figures/fig-11-2.svg)


When you search for "nike running shoes," Elasticsearch doesn't read the products. It just looks at its index, finds the lists for "nike," "running," and "shoes," and instantly finds the products that are common to all three lists (in this case, Product 1 and Product 88). This is why it can find matches in millions of documents in milliseconds.

**Superpower \#2: Advanced Text Analysis (The Intelligence)** Elasticsearch doesn't just store the text; it *analyzes* it to understand its meaning. When we index a product named "Nike's Best Running Shoes," it performs a series of steps:

- **Tokenization:** It breaks the sentence into individual words, or "tokens": Nike's, Best, Running, Shoes.
- **Normalization:** It converts everything to lowercase: nike's, best, running, shoes.
- **Stemming/Lemmatization:** It reduces words to their root form. Running becomes run, and Shoes becomes shoe. This means a search for "run shoe" will now match "Running Shoes." This single feature solved a huge part of our problem.
- **Synonym Support:** We could provide Elasticsearch with a custom dictionary, teaching it that "sneakers," "trainers," and "kicks" are all synonyms for "shoes." Now, a search for "Nike sneakers" would correctly find our "Nike Running Shoes."

**Superpower \#3: Relevance Scoring (The Ranking)** This is what separates a good search from a great one. Elasticsearch doesn't just find results; it **ranks them by relevance**. It uses a sophisticated algorithm (like BM25) that acts like a smart salesperson. It knows that a match in the product_title field is far more important than a match in the product_description. It gives more weight to rarer keywords. The result is that the products the user is most likely to buy always appear at the top.

**Superpower \#4: Fuzzy Matching (The Typo Forgiveness)** Finally, Elasticsearch is built for humans. It can be configured to handle typos and spelling mistakes. If a user searches for **"runing sheos,"** Elasticsearch can be tuned to recognize that this is probably a misspelling of "running shoes" (it measures the "edit distance" between words) and return the correct results. For users typing quickly on a mobile phone, this is a game-changer.

**Superpower \#5, the one we needed most: analyzers you can build yourself.** Every example above is in English, and our customers were not searching in English. They were searching in Hinglish. A buyer in Indore looking for rice types "chawal". Another types "chaval". A third types "चावल". The seller listed the product as "Basmati Rice 5kg". Four spellings, three scripts, one product, and no off-the-shelf search engine on earth handles that out of the box, because the problem is specific to a country where people type their own language in a borrowed alphabet with no agreed spelling.

Elasticsearch let us build an **analyzer** for it, a pipeline of our own design that every product name and every query passed through. Ours did four things: it transliterated Devanagari to Latin with the ICU plugin, so "चावल" became "chaval" before indexing; it applied a **phonetic** filter so that "chawal", "chaval" and "chawl" collapsed to the same token; it ran a **synonym** file we maintained by hand and grew from search logs, mapping `chawal, chaval, rice`, `atta, flour`, `doodh, milk`, and a few thousand more; and only then did it stem and lowercase the way an English analyzer would. The synonym file became one of the most valuable assets the company owned, because it was built from a million real shoppers' spellings, and nothing you can download has that. A search for "chawal" returned "Basmati Rice 5kg" ranked first, and the Diwali campaign that opened this chapter would have worked.

The decision was made. Elasticsearch was the genius clerk we needed to hire. We would build a new, dedicated microservice just for search.

The only remaining question was a familiar one: how do we keep this new, specialized engine perfectly in sync with our main database? The answer, once again, lay in our powerful central nervous system: Kafka.

### The Implementation (Powered by Kafka)

We had found our genius clerk in Elasticsearch. The final piece of the puzzle was to build its office and ensure it received a real-time feed of every single update happening in our main library. We needed to keep the search index perfectly synchronized with our master database.

A few chapters ago, this would have been a complex engineering challenge, requiring a custom-built, fragile pipeline. But now, thanks to our investment in building a central nervous system with Kafka, the solution was incredibly simple and elegant.

#### A New Listener on the Same Topic

Our Kafka and Debezium setup was already the "source of truth" for all changes happening on our platform. We didn't need to build a new data pipeline; we just needed to have our new search service subscribe to the existing one.

- We built a new, standalone microservice called the search-service. Its only job was to manage the Elasticsearch cluster and expose a search API to our storefront.
- We made this new service another **consumer** of our existing Kafka topics.

That was the entire architectural design. We were plugging a new appliance into the power grid we had already built.

#### The Quote, and the Cluster We Ran Instead

The appliance itself had a price tag, and the quote arrived before the architecture did. In July 2020, two months after launch, we had already asked the company behind Elasticsearch what a hosted cluster would cost. The answer was **$41,002 a year** for their cloud service on the Gold support tier, **$47,314** on Platinum, infrastructure included; or, if we ran it ourselves, a support contract for a five-node cluster at **$22,000** or **$33,000** a year. For a company that had been live for eight weeks and had not raised money, forty thousand dollars for search was not a line item, it was the budget. We said we would think about it, and we did what Chapter 9 described us doing with Kafka a year later: we read the documentation and ran it ourselves, on our own machines, for the cost of the machines.

Self-hosting Elasticsearch is a short list of rules, and every one is written in someone's outage.

- **Three master-eligible nodes, never two.** Elasticsearch elects a master, and an election needs a majority. With two nodes, a network blip between them lets each believe the other is dead and both become master: a split brain, with two clusters accepting writes to the same index. Three nodes, with a quorum of two, cannot split. Our first cluster was three nodes that were both master-eligible and data-holding, which is fine until you are large enough to separate the roles.
- **Heap at half the RAM, and never above 31GB.** The JVM heap holds the index structures; the other half of the machine's memory is left for the operating system's file cache, which is where Lucene actually reads the index from. Give the heap more and you starve the cache and get slower. Give it more than about 31GB and the JVM loses compressed object pointers and gets slower again. 64GB machines with 31GB heaps are the standard shape for a reason.
- **One index, routed by store.** We did not create an index per store; a million indexes would have killed the cluster with overhead. One `products` index, every document carrying its `store_id`, and, the important part, **routing** by `store_id`, so that all of one store's products live on the same shard. A storefront search hits one shard instead of all of them, and a thousand stores searching at once spread across the cluster instead of each one fanning out to every node. Five primary shards, one replica each, which is more than three nodes need and left room to add nodes without resharding.
- **Watch the disk watermarks.** At 85 percent disk, Elasticsearch stops allocating new shards to a node; at 95 it makes every index on that node read-only to save itself, and writes start failing with an error that looks like a bug in your code. We found out the second way.
- **Snapshots to object storage, daily.** The index can be rebuilt from Kafka, but a snapshot restores in minutes and a rebuild takes an hour; both existed.

The machines cost a few hundred dollars a month. The support contract we did not buy would have cost more than the engineer who learned the rules above, once.

#### The Data Flow: One Event, Multiple Actions

The new, complete data flow for a product update was a perfect illustration of the power of a decoupled, event-driven architecture.

- A seller creates or updates a product. The change is saved to our master **PostgreSQL** database in Mumbai.
- **Debezium**, our Change Data Capture agent, is constantly watching the database's transaction log. It sees the change instantly.
- Debezium produces a detailed, structured message containing the new product data to the product_updates topic in **Kafka**.
- Now, two completely independent services, both subscribed to this same topic, spring into action simultaneously:
  - **Consumer \#1 (The Cache Invalidator):** Our existing service sees the message, reads the store_id, and sends a command to **Redis** to delete the old, stale cache for that store.
  - **Consumer \#2 (The New Search Service):** Our new service also receives the exact same message. It parses the full product data, transforms it into a JSON document, and sends it to the **Elasticsearch** cluster to be indexed.

This system was beautiful. The monolith application, which handled the seller's initial action, had **zero knowledge** that a search engine or a cache even existed. Its only job was to save data to the database. The downstream systems - caching, search, and in the future, analytics or a recommendation engine - could all independently subscribe to the stream of events and react accordingly. We could add new features powered by these events without ever touching our core application code.

The result was a transformative upgrade to the Dukaan platform. The new search was typo-tolerant, context-aware, and returned highly relevant results in milliseconds. Our sellers were overjoyed; their products were now easily discoverable, and we saw a direct and significant increase in sales originating from the search bar. We had turned a critical weakness into a powerful, best-in-class feature.

#### Changing the Index Without Downtime

The analyzer above was not our first. It was our fourth, and each version meant changing the index **mapping**, the schema that tells Elasticsearch how every field is analysed, and a mapping cannot be changed on a live index. The text has already been tokenised the old way. The only option is to build a new index with the new mapping and move everything into it, and the naive way to do that takes search offline for an hour.

The pattern that avoids it is the **alias**. The application never talked to an index by name. It talked to an alias, `products`, which pointed at whichever real index was current: `products_v3`. To change the analyzer we created `products_v4` with the new mapping, filled it, and then, in one atomic request, switched the alias from v3 to v4. Searches that began a millisecond before the switch finished on v3; the next one hit v4; no request ever saw an empty index. v3 was deleted a day later, after we were sure.

![Figure 11.2: The search pipeline and the alias swap. The indexer consumes the compacted product topic into Elasticsearch; a new index is filled from offset zero, then the products alias is switched to it atomically.](figures/fig-11-1.svg)


Filling v4 is where Chapter 9 pays off a second time. The product topic in Kafka was compacted, so it contained the current state of every product. A new consumer group reading it from offset zero rebuilt the entire index, a few million documents, in about forty minutes, with no query to PostgreSQL and no load on the primary. The database never knew we had reindexed. That is the real reason to keep a compacted log of your core entities: any derived store, a search index, a cache, an analytics table, can be rebuilt from it whenever it needs to change shape.

#### When the Index Lies

A search index is a copy, and copies drift. Three things made ours disagree with the database, and each needed its own fix.

- **Deletes.** A deleted product was a row that disappeared, and the first consumer only knew how to upsert. Debezium emits a **tombstone**, a message with the key and a null value, when a row is deleted; the consumer had to handle it by deleting the document, which it did not until a seller asked why a product he had removed was still appearing in search.
- **Out-of-order updates.** Two edits to the same product in quick succession could, with a consumer restart in between, be applied in the wrong order, leaving the index with the older name. The fix was to index each document with the row's `updated_at` as its **version**, and let Elasticsearch reject any write carrying an older version than the one it holds. Idempotent and order-safe in one line.
- **Silent consumer bugs.** A bug that mishandled one field for a day left thousands of documents subtly wrong and nothing alerting. The safeguard was a nightly **reconciliation**: count products per store in Postgres, count documents per store in the index, and for any store where the numbers disagreed, reindex that store from the topic. It ran in minutes and caught drift we would otherwise have learned about from sellers.

The storefront also learned to degrade. If Elasticsearch was down or slow, a search did not return an error; it fell back to the Postgres full-text query from the start of the chapter, worse but alive, with the same circuit-breaker idea Redis had taught us in Chapter 7. A seller's customers should never see a blank page because a secondary system is unwell.

#### One Index, Many Shops

A last design point, because it is the one that made this a platform feature rather than a feature. Every store on Dukaan got the search described in this chapter, including the kirana with eleven products, and it cost them nothing, because it was one cluster, one index and one analyzer serving a million shops at once. A Shopify merchant pays for a search app from a marketplace and configures it alone. Our sellers typed a product name into a form, and forty milliseconds later a shopper in another city could find it by a spelling neither of them had thought of. That is what multi-tenancy, decided in twenty lines of `models.py` on a Saturday morning, buys you nine chapters later.

## Chapter 11: Key Takeaways

- **ILIKE '%term%' cannot use an index and scans the table; it also matches nothing a human would expect. Start with Postgres full-text search (tsvector + GIN) and move to a search engine when you need typo tolerance, synonyms and tunable relevance.**
- **An inverted index maps every term to the documents containing it, which is why a search over millions of products is a few list intersections, not a scan.**
- **Build the analyzer for your users' language, not the engine's. Transliteration, a phonetic filter and a synonym file grown from real search logs are what make "chawal" find "Basmati Rice".**
- **Self-host with three master-eligible nodes (quorum of two, no split brain), JVM heap at half the RAM and never above 31GB, and alerts on the 85% / 95% disk watermarks.**
- **One index for all tenants, routed by store_id, so a store's search hits one shard. An index per tenant does not scale past a few thousand.**
- **The application queries an alias, never an index. Reindex into a new index, swap the alias atomically, delete the old one. Zero downtime for every mapping change.**
- **Rebuild derived stores from the compacted Kafka topic, not the database: a full reindex with zero load on the primary.**
- **Copies drift: handle Debezium tombstones for deletes, use updated_at as the document version to reject stale writes, and reconcile counts per store nightly.**
- **When the search engine is down, fall back to the database query. A degraded search beats an error page.**

## Chapter 12: The Delivery Boy: CDNs for Static Assets

As our platform grew, so did our ambition. We were no longer just an Indian company; sellers were organically discovering us from all over the world. We had stores popping up in Southeast Asia, Europe, and even South America. We were solving a global problem.

This global reach, however, exposed a new weakness in our architecture, one that had nothing to do with CPU, memory, or our code. It had to do with the plain, old, inescapable physics of the speed of light. Our servers were in Mumbai, but our users were everywhere. And for those users, our site was painfully slow. This chapter is about how we solved our global performance problem by building our own international delivery network.

### The Long Haul

The first sign of trouble came from a seller in Brazil. She ran a small shop selling handmade crafts and had fallen in love with Dukaan's simplicity. But she had a problem. "Your platform is wonderful," she wrote to our support team, "but my customers here in São Paulo tell me the product images take forever to load. They think my website is broken."

At the exact same time, Suumit forwarded me our monthly AWS bill with a single line item highlighted in red: **Data Transfer Out from EC2**. The cost was spiraling, growing much faster than our server costs.

We were facing another two-headed dragon. Our international users were having a terrible experience, and a mysterious line item on our AWS bill was eating our profits. As it turned out, the two problems had the exact same cause.

#### The Mumbai Library

All of our infrastructure - our application servers, our load balancers, our databases - was located in one single place: the Amazon Web Services (AWS) data center region in Mumbai. This was great for our Indian users, but terrible for everyone else.

Let's think about the journey of a single product image.

- Our seller in São Paulo uploads a beautiful, high-resolution photo of her craft. That 2MB image file has to travel over 14,000 kilometers across the internet's undersea cables to our server in Mumbai to be stored.
- A customer, also in São Paulo, visits her store. Their web browser requests that image.
- The request travels 14,000 km from São Paulo to our Mumbai server.
- Our server finds the 2MB image and sends it all the way back across those 14,000 km to the customer's browser in São Paulo.

This round trip, dictated by the speed of light, adds seconds of delay to the loading of every single image. This was why our Brazilian seller's store was so slow for her local customers.

This also explained our massive AWS bill. That line item, "Data Transfer Out," is essentially the postage fee that AWS charges you to send data from their data centers out to the public internet. Every time we served an image to a user, we were paying a small fee. Serving millions of large image files to a global audience meant we were paying a fortune in digital postage.

Our server was acting like a single, central library in Mumbai that held all the world's photo albums. If someone in Brazil wanted to see a photo, we were literally mailing them a copy. It was slow, and it was expensive.

#### What a CDN Is

The solution to this problem is a **Content Delivery Network**, or **CDN**.

A CDN is a global network of servers specifically designed to deliver static content (like images, videos, CSS, and JavaScript files) to users as fast as possible.

- **Analogy:** Instead of one central library in Mumbai, imagine a global franchise of libraries. There's a main branch in Mumbai, but there are also local branches in São Paulo, London, Singapore, and Tokyo. When a new photo album is published in the main Mumbai library (our "origin" server), a copy is automatically sent to every franchise library around the world.

Now, when our customer in São Paulo wants to see a photo:

- Their request doesn't go to Mumbai. It is automatically routed to the nearest "library branch", the CDN's **edge location** in São Paulo.
- The São Paulo edge location already has a copy of the photo. It serves it directly to the customer, almost instantly.

This process is called **caching at the edge**. The first time a user in a region requests a file, the edge location fetches it from our origin server in Mumbai and saves a copy. For every subsequent user in that same region, it serves the cached copy.

![Figure 12.1: Origin and edge. A shopper in São Paulo still fetches the HTML from the Mumbai origin, 14,000 km away, while images come from the local edge cache in milliseconds after the first miss.](figures/fig-12-1.svg)


A CDN solves both of our problems at once:

- **Speed:** By serving images from a server that is physically close to the user, we could cut the load time from seconds to milliseconds. The experience for our Brazilian users would be just as fast as for our Indian users.
- **Cost:** The data is now being served from the CDN's network, not ours. CDN providers buy bandwidth in massive bulk and can serve data far more cheaply than we can from our application servers. This would drastically slash our "Data Transfer Out" bill.

We understood the concept. It was time to sign up for a global library franchise and teach our application how to use it.

### The Global Delivery Network

We understood the theory of CDNs perfectly. It was a simple, elegant solution to both our global speed problem and our spiraling data transfer costs. Now, it was time to implement it.

Since our entire infrastructure was already running on Amazon Web Services (AWS), the natural choice was to use their native CDN solution, **Amazon CloudFront**. This meant we could manage our CDN from the same console as our servers and databases, keeping things simple.

#### Setting Up CloudFront

The process of setting up a CDN involves three main steps: creating a central storage location for your original files, configuring the CDN to pull from that location, and finally, telling your application to use the new CDN links.

**Step 1: The Origin - Amazon S3**

The "main library" already existed. Since Chapter 4, every uploaded image had lived in S3-compatible object storage rather than on a web server, first DigitalOcean Spaces and, after the move to AWS, an **S3** bucket in Mumbai, `dukaan-product-images`. S3 is a massive, eleven-nines-durable, very cheap hard drive in the cloud, built for exactly this. It was already the single source of truth for every product photo. What it was not was fast for anyone outside India, because a bucket, however durable, lives in one region, and we had been serving images to São Paulo from Mumbai, paying AWS's egress fee on every byte.

**Step 2: Creating a CloudFront "Distribution"**

With our origin library in place, we went to the AWS CloudFront console and created a new "Distribution," which is what they call a CDN configuration. The setup was a simple wizard:

- **Origin Domain:** We told CloudFront where to find the original files. We pointed it directly to our existing S3 bucket.
- **Cache Behavior:** We configured the rules for our global franchise of libraries. We set a **TTL (Time-To-Live)** of 24 hours. This meant that once an edge location cached an image, it would serve that copy for 24 hours before checking back with our S3 bucket in Mumbai to see if there was a newer version.
- **Deployment:** We clicked "Create Distribution." AWS then spent about 15 minutes deploying our new configuration across its entire global network of hundreds of edge locations.

When it was finished, AWS gave us a unique domain name for our CDN, something like d123xyzabcdef.cloudfront.net. This was now the public address for our global delivery network.

**Step 3: Updating our Application**

This was the final step. Our website's code was still generating old image links. An image URL looked like this: <https://mydukaan.io/media/seller123/product.jpg>

We had to update our code to generate new links that pointed to the CDN instead. We also set up a custom, more professional-looking domain name, cdn.mydukaan.io, that pointed to the ugly CloudFront address. The new image URLs now looked like this: <https://cdn.mydukaan.io/seller123/product.jpg>

Two details in that code change mattered more than the CDN itself, and they are the part most teams get wrong.

**Every URL had to be unique forever.** A CDN caches by URL. If a seller replaces `product.jpg` with a new photo under the same name, every edge on earth keeps serving the old one until its TTL expires, and the seller files a ticket that their photo "won't change." So we never overwrote a file. Every upload got a new key, a content hash or a UUID, `/seller123/8f3a9c2e.jpg`, and the database pointed at the new one. The old file sat in S3 unreferenced until a cleanup job removed it. The same rule applied to our own CSS and JavaScript: the build stamped each file with a hash of its contents, `storefront.3f9a2c1.css`, so a deploy produced new URLs and the old ones could be cached for a year without a thought.

**Tell the CDN how long to keep things.** The `Cache-Control` header on the response is the instruction, and with unique URLs it can be aggressive: `Cache-Control: public, max-age=31536000, immutable`. One year, and `immutable` tells the browser not to even ask whether the file has changed. Without unique URLs you are forced into short TTLs and purges; with them, cache invalidation, the hard problem from Chapter 7, simply never arises for static files, because nothing is ever updated in place. We set that header on every object at upload and never touched a purge button for images again.

![Figure 12.2: Two cache lifetimes. A content-hashed stylesheet is fetched once and served from cache for a year under max-age=31536000, immutable; the store page HTML is built at the origin on every request.](figures/fig-12-2.svg)


We deployed the code change. The surgery was complete.

#### A Faster Site and a Cheaper Bill

The impact was immediate and dramatic.

We reached out to our seller in Brazil and asked her to check her store again. The first time she loaded it, it was still a bit slow. This was the "cache miss": CloudFront's edge location in São Paulo was seeing her images for the first time and pulling them from our S3 bucket in Mumbai.

But the next time she, or any other customer in South America, loaded the page, the experience was completely different. The images were served instantly from the São Paulo edge location. Her page load time dropped from over 6 seconds to under 2. She was thrilled.

At the end of the month, Suumit and I looked at the AWS bill. The "Data Transfer Out from EC2" line item had been decimated. It was replaced by a new, much smaller line item for "CloudFront." We had cut our bandwidth costs by over 70%.

The two-headed dragon was slain. With one relatively simple architectural change, we had drastically improved the user experience for our global customers and saved a huge amount of money in the process.

### Three CDNs

CloudFront was the right first CDN for the same reason Confluent was the right first Kafka: it was there, it was integrated, and it took an afternoon. It was not the last. Over the following years we moved to **Fastly**, and then to **Bunny**, and the reasons were the same reason each time, which is the reason this chapter exists at all: bandwidth is a commodity and the price varies by a factor of ten depending on who you buy it from.

The numbers, roughly, as they were when we made each move. CloudFront charged in the range of **$0.085 to $0.17 per gigabyte** delivered, depending on the region, with Asia and South America at the expensive end, exactly where our users were. Fastly was similar on bandwidth, around **$0.12 per gigabyte** in our regions plus a per-request fee, but bought us two things CloudFront did not have: instant purge, under a second worldwide, for the few assets we did need to invalidate, and a programmable edge where we could run logic in front of the cache. Bunny, when we found it, was charging **$0.01 to $0.03 per gigabyte** in most of the world and under $0.06 in the expensive regions, with a volume tier below that. At our delivery volumes, moving from Fastly to Bunny cut the CDN bill by roughly **80 percent** for a measurable but acceptable loss in edge footprint and a slightly higher miss rate in a few far-flung cities.

What made the moves cheap was the architecture we had, not the providers. A CDN sits between a hostname and an origin, and we controlled both. The hostname was `cdn.mydukaan.io`, a CNAME we owned. The origin was an S3-compatible bucket with `Cache-Control` set on every object. Switching CDNs was, each time, the same four steps:

1.  **Create the new CDN with the same origin.** Point it at the bucket. It is empty.
2.  **Warm it.** A script requested the few hundred thousand most-served URLs through the new CDN's own hostname, so its edges had copies before any user did. Without this, flipping over produces a stampede of misses against the origin, the Chapter 7 lesson one layer out.
3.  **Lower the DNS TTL on `cdn.mydukaan.io` to sixty seconds a day ahead**, then change the CNAME to the new provider.
4.  **Watch hit ratio and error rate for a day. Then delete the old distribution.**

Nobody's URLs changed. No code deployed. The application never knew. If you take one lesson from this chapter beyond "use a CDN," take this one: **put the CDN behind a hostname you own and an origin you own, and you can change CDNs the way you change a phone plan.** The teams that cannot are the ones who let the provider's hostname into their HTML.

The cost thread runs under all of it, and it points at Chapter 20. The line item that started this chapter, "Data Transfer Out," is AWS charging around **nine cents per gigabyte** for bytes leaving its network, while the same bytes from a bandwidth specialist cost a cent or two. Egress is the cloud's quietest tax, invisible when you are small and the fastest-growing line on the bill when you are not. On the AWS statement that forced the decision in Chapter 20, data transfer alone was about seven thousand dollars a month, and that was *after* the CDN had taken the images off it. Moving the images to a CDN was the first time we noticed the tax. It would not be the last.

### The Image Itself

A CDN delivers a file fast. It does not make the file smaller, and the file was the other half of the Brazilian seller's problem.

Her craft photos were 2 to 5 megabytes each, straight from a phone camera, because Chapter 2 had stored them raw and Chapter 4 had moved them to object storage without changing a byte. A storefront with twenty products was downloading sixty megabytes of images onto a phone, over a mobile connection, in a country where data is not free. Serving that from São Paulo instead of Mumbai made it arrive sooner. It did not make it sensible.

So the `image-resizer` service that appeared as "three containers" in Chapter 10 earns its mention here. On upload, it produced variants of every image: a **thumbnail** at 200 pixels for the product grid, a **medium** at 800 for the product page, and the original kept for zoom. Each variant was encoded at a quality setting around 80 and, for browsers that supported it, in **WebP**, which is a quarter to a third the size of a JPEG at the same visual quality. The storefront requested the variant that fit the slot. The twenty-product grid went from sixty megabytes to about **two**, and the metric that Google later made everyone care about, Largest Contentful Paint, the moment the biggest image on the screen finishes loading, fell from seconds to a few hundred milliseconds on a mid-range Android.

Later, Bunny's edge did part of this for us: an optimizer that resized and re-encoded on the fly from a query string, `?width=400&format=webp`, cached per variant at the edge, which let us stop pre-generating variants for every size the designers invented. Both approaches work. Resizing on upload costs compute once and storage forever; resizing at the edge costs compute on the first request per variant and nothing to store. We ended up with both, variants for the three standard sizes and the edge for everything else.

Two measurements ran on the CDN from the day it went live. **Cache hit ratio**, which for immutable images should sit above 95 percent and did; a dip meant a bug had made URLs vary per visitor, the same disease Redis caught in Chapter 7. And **bytes served per page**, which is the number the seller's customer actually pays for, in rupees to a telecom and in seconds of waiting. We put both on the morning dashboard next to the storefront's p99.

#### What a CDN Cannot Do

Everything in this chapter is about files that do not change: images, stylesheets, scripts. The page itself, the HTML that lists a store's products with today's prices, is built by our application on every request, and a CDN in front of Mumbai cannot cache it without serving stale prices or knowing when to purge. For the Brazilian seller's customers, the images now came from São Paulo in milliseconds and the HTML still came from Mumbai in 300. The CDN had solved the wrong half of the page, or rather, the easy half.

That is the limit of the delivery-boy model, and it is the gap that Chapters 15 and 16 exist to close: not a CDN for the files, but the whole kitchen, application and database, in every region. If you have ever wondered why Zepto can bring you a packet of Maggi in ten minutes and nobody can bring you a cooked plate of it in ten, you already understand the problem; Chapter 16 is the long version. The first step toward that was already taken here, without our noticing. We had learned that you can put a copy of something near the user and keep it fresh with a rule. The rest of the book is about making the "something" bigger.

## Chapter 12: Key Takeaways

- **A CDN caches by URL. Never overwrite a file; give every upload and every build artifact a unique, content-hashed name, and static-file invalidation stops being a problem you have.**
- **With unique URLs, set Cache-Control: public, max-age=31536000, immutable on every object. A one-year TTL is correct when nothing is ever changed in place.**
- **AWS egress costs around $0.09/GB; CDN bandwidth costs $0.01–0.17/GB depending on provider and region. The spread is why CDNs pay for themselves and why egress is the cloud's quietest tax.**
- **Own the CDN hostname (cdn.yourdomain) and the origin (an S3-compatible bucket). Then switching providers is warm, lower DNS TTL, flip the CNAME, watch for a day. We did it twice.**
- **Warm a new CDN before cutting over, or the flip is a stampede of misses against your origin.**
- **Deliver the right size: thumbnail, medium and original variants, quality ~80, WebP where supported. A 60MB product grid became 2MB; LCP fell from seconds to hundreds of milliseconds.**
- **Watch cache hit ratio (\>95% for immutable assets) and bytes per page. A falling hit ratio means URLs started varying per visitor.**
- **A CDN serves the files, not the page. Dynamic HTML still makes the long trip to the origin, and that is the problem the edge network in Chapters 15–16 solves.**

## Chapter 13: The Conductor: Orchestrating Everything with Kubernetes

Docker had changed our world. The "it works on my machine" problem vanished. Our deployments were consistent, and our servers were packed more efficiently than ever before. We felt like we had discovered a superpower. We could package any piece of our application into a tidy, portable box and run it anywhere.

But we soon discovered the dark side of this new power. We had traded a fleet of a few dozen messy virtual machines for an army of hundreds of neat, tidy containers. And an army needs a general. A fleet needs an admiral. Our new containerized world was a new kind of chaos, and we were trying to manage it all by hand.

This chapter is about our journey into the complex but powerful world of container orchestration, and how we found the conductor for our orchestra: **Kubernetes**.

### The Orchestra Without a Conductor

The first few months after we adopted Docker felt like a productivity explosion. But as we broke more services out of our monolith and our container count grew from a dozen to over a hundred, the operational reality started to become a nightmare. I had become the company's highest-paid, most-stressed manual dockworker.

The breaking point came at 2 AM on a Saturday.

An alert jolted me awake: "Host Unreachable: app-server-07". One of our EC2 instances had suffered a hardware failure and gone offline. In the old days, this would have been a simple problem to solve with our load balancer. But this one server had been running 30 different containers for various services - part of our API, the cache invalidator, an image resizing service, and more.

My "fix" was a frantic, manual scramble.

- Spin up a new, empty EC2 instance.
- SSH into it and install Docker.
- Try to remember which 30 containers were running on the dead server.
- Manually type out 30 different docker run ... commands, trying not to make a typo in the long image names or port mappings at 2 AM.

It took me almost an hour of stressful, error-prone work to restore the services. The system worked, but the process was fragile, dependent on my memory and typing skills. It was not a real solution.

Deployments were just as terrifying. Releasing a new version of the storefront-service now meant updating 50 running containers across our fleet of servers. We had to do a complex manual dance of stopping an old container, starting a new one, waiting for it to be healthy, and then moving to the next one, hoping we didn't cause any downtime for our users.

Suumit could see the strain. "You look like you haven't slept in a week," he said during one of our calls. "We're shipping faster, but you've become the bottleneck. We can't have the entire company's stability depend on you manually typing commands into a terminal."

He was right. I was spending my nights fighting operational fires instead of my days building a better product. I started researching how other companies managed containers at scale. And one name kept appearing, a name that seemed impossibly complex and intimidating: **Kubernetes**.

The learning curve looked like a vertical wall. The documentation was filled with strange new words: Pods, Deployments, Services, Ingress, ReplicaSets, YAML files. It felt like learning a new, alien language. But the promise was too great to ignore. The promise of an automated, self-healing system.

I told Suumit, "I need to go dark for a week. I'm going to lock myself in a room and learn this Kubernetes thing. I think it's the only way we can survive the next stage of our growth."

#### We Need a Container Manager

My week-long journey into the Kubernetes rabbit hole confirmed what I suspected. We weren't just missing a tool; we were missing an entire category of software. Our manual process was failing in four key ways:

- **No Self-Healing:** When a container crashed, it stayed dead until a human restarted it. When a server died, its containers were gone forever until a human rebuilt them elsewhere.
- **No Intelligent Scheduling:** We were manually deciding which containers should run on which server, leading to inefficiency.
- **No Automated Rollouts:** Deploying new code was a risky, manual process of stopping and starting containers.
- **No Service Discovery:** How could our order-service container reliably find and talk to one of the 50 user-service containers when they could be starting, stopping, and moving between servers at any time?

We didn't just need to *run* containers. We needed a system to *manage* their entire lifecycle automatically. We needed a container orchestrator.

#### What an Orchestrator Does

Our containers were an orchestra of a hundred talented musicians with no conductor, and a hundred musicians told to "play" produce noise. A **container orchestrator** is the conductor: it holds the sheet music (the state you want), seats the musicians (schedules containers onto servers), cues them in and out (starts, stops, replaces), and when a violinist's string breaks, motions another to take the part, without stopping the music. It does not replace Docker; Docker is still the instrument each musician plays. **Kubernetes is the conductor**, and the rest of this chapter is learning to read its music.

### Learning the Sheet Music

My week-long deep dive into Kubernetes was a humbling experience. It was clear that this was the answer to our problems, but the concepts were abstract and the terminology was alien. To command our new container orchestra, I first had to learn the language of the conductor.

I discovered that Kubernetes is built on a few simple, powerful ideas. Once you understand these core building blocks, the entire system starts to make sense.

#### Nodes, Pods, Services, Deployments

Let's break down the fundamental vocabulary of Kubernetes.

**1. Nodes: The Musicians' Chairs**

A **Node** is a single server - a physical or virtual machine - that is part of our fleet. It's a worker machine that has been configured to be part of the Kubernetes "cluster." Its job is to be ready and waiting for instructions from the conductor.

- **Analogy:** The **Nodes** are the chairs on the orchestra's stage. They are the physical locations where the musicians will sit and play. We took our fleet of EC2 instances, installed the necessary Kubernetes software on them, and they became the Nodes in our new cluster - a set of empty, ready-to-use chairs.

**2. Pods: The Musician**

This is the most fundamental concept. In the Docker world, the smallest unit is a container. In the Kubernetes world, the smallest deployable unit is a **Pod**.

A Pod is a wrapper around one or more containers. For 99% of cases, it's simplest to think of a **Pod as a single running container**.

- **Analogy:** A **Pod** is a single **musician sitting in their chair**. The Pod provides the immediate environment for the container - the networking, the storage, the space to exist. We never tell Kubernetes to "run a container." We always tell it to "create a Pod," and the Pod's configuration specifies which container image to run inside it. This extra layer of abstraction is what gives Kubernetes its power.

**3. Services: The Section Signpost**

Pods are mortal. They can crash and be replaced. When Kubernetes replaces a crashed Pod, the new Pod will have a brand new, different internal IP address. This creates a huge problem: if our storefront-service Pods need to talk to our api-service Pods, how can they find them if their addresses are constantly changing?

The answer is a **Service**. A Service provides a single, stable network endpoint (a consistent IP address and DNS name) for a group of Pods.

- **Analogy:** The orchestra has 20 violinists (Pods). You don't want the conductor to have to keep track of each violinist's personal name. Instead, there's a large signpost in front of their section that simply reads "**Violins**" (the Service). The Service knows which violinists are currently healthy and present. When the storefront-service wants to talk to the API, it doesn't ask for a specific Pod; it just sends a request to the stable address of the "api-service." The Service acts as an internal load balancer, receiving the request and forwarding it to one of the healthy API Pods behind it. If one API Pod dies and is replaced, the Service automatically updates its list of healthy endpoints. The storefront never knows or cares.

**4. Deployments: The Sheet Music**

This is where it all comes together. A **Deployment** is where we, the humans, describe our desired state. It's the blueprint that tells the conductor exactly what we want the orchestra to play.

- **Analogy:** The **Deployment** is the **sheet music** given to the conductor. This sheet music contains all the critical instructions:
  - **"I need 50 replicas of the storefront-service Pod."** (How many musicians should be in this section).
  - **"They must use the Docker image dukaan/storefront:v2.1."** (Which version of the instrument they should play).
  - **"When I give you a new version of the music, perform a rolling update: replace the musicians one by one so the music never stops."** (The strategy for deploying new code without downtime).

The true magic of Kubernetes lies in what it does with this sheet music. The conductor (the Kubernetes control plane) is in a constant loop, comparing the Deployment (the desired state) with what's actually happening on the stage (the current state).

If the sheet music says there should be 50 storefront Pods, but the conductor only counts 49 because one has just crashed, it doesn't panic. It simply says, "The current state does not match the desired state," and immediately creates a new storefront Pod on a healthy Node to bring the count back to 50. This is the self-healing power we were dreaming of.

We understood the concepts. We had the vocabulary to describe our needs: We wanted a **Deployment** that would manage a set of **Pods** running on our **Nodes**, and a **Service** to let them talk to each other.

![Figure 13.1: Kubernetes in one picture. The control plane schedules Pods onto Nodes, a Service gives the storefront Pods one stable address, and the Ingress is the single front door; every container declares requests and limits.](figures/fig-13-1.svg)


Now, it was time to learn how to write the sheet music itself.

### Writing the Sheet Music (YAML)

We had learned the concepts. We knew that Kubernetes was the conductor who would manage our orchestra of containers using a "sheet music" of our desired state. Now it was time to learn how to write that music. This meant embracing a new way of thinking about infrastructure and learning the language of Kubernetes: **YAML**.

#### Declarative, Not Imperative

Everything we had done until now was **imperative**: a sequence of commands. SSH here, run this, SSH there, run that. A micromanager telling an apprentice how to build a chair, leg by leg, and standing there confused when a leg is missing.

Kubernetes is **declarative**: you describe the end state and let the system work out the steps. "Fifty copies of this image, behind this address, updated one at a time." A blueprint handed to a carpenter whose entire job is to make reality match it, and to keep making it match when a leg goes wobbly at 2 AM. The Kubernetes control plane is a **reconciliation loop**: compare the desired state with the actual state, forever, and close the gap. The blueprints are written in **YAML**, a human-readable format of indented key-value pairs, and here is our first one.

#### Our First Deployment YAML

It was time to write the sheet music for our storefront-service. We created a file named storefront-deployment.yaml. It looked intimidating at first, but it's just a precise description of what we want.

Let's break down our first Deployment blueprint, line by line.

```
# 1. The API version and Kind tell Kubernetes what type of object this is.
# We are creating a "Deployment".
apiVersion: apps/v1
kind: Deployment

# 2. Metadata is data about the object itself, like its name.
metadata:
  name: storefront-deployment

# 3. The Spec (Specification) is the most important part.
# This is our desired state - the blueprint for the chair.
spec:
  # 4. We want 50 identical copies of our application running.
  replicas: 50

  # 5. This tells the Deployment how to find the Pods it's supposed to manage.
  # It looks for any Pods that have the label "app: storefront".
  selector:
    matchLabels:
      app: storefront

  # 6. This is the template, or blueprint, for the Pods themselves.
  # The Deployment will create 50 Pods based on this template.
  template:
    metadata:
      # 7. We give the Pods a label so the Deployment can find them.
      labels:
        app: storefront

    spec:
      # 8. This section defines the containers to run inside the Pod.
      containers:
        - name: storefront-container
          # 9. This is the most critical line: the specific Docker image to run.
          image: dukaan/storefront:v2.1

          # 10. Tell Kubernetes which port our application is listening on inside the container.
          ports:
            - containerPort: 8000
```

#### The Magic of kubectl apply

This YAML file is just a text file. It doesn't do anything on its own. We needed a way to hand this sheet music to our conductor. The command for this is kubectl (pronounced "koob-control"), the primary tool for interacting with a Kubernetes cluster.

We ran a single command:

```
kubectl apply -f storefront-deployment.yaml
```

And then, the magic began.

Kubernetes read our file. It saw that the desired state was "50 Pods running the dukaan/storefront:v2.1 image." It looked at the current state of the cluster and saw "0 matching Pods." The reconciliation loop kicked in. Kubernetes's scheduler intelligently found space on our various Nodes and, over the next few seconds, spun up exactly 50 copies of our storefront Pod.

The real power became clear when we needed to deploy an update. We had a new version of our code, v2.2. We simply edited the YAML file and changed one line: image: dukaan/storefront:v2.2.

Then, we ran the **exact same command**: kubectl apply -f storefront-deployment.yaml.

We didn't have to tell Kubernetes how to perform the update. It looked at the new blueprint, compared it to the running system, and understood the difference. It automatically initiated a "rolling update," killing one old v2.1 Pod and starting one new v2.2 Pod, waiting for it to be healthy before moving on to the next one. It did this across all 50 replicas without any downtime. It was the safe, automated, and boring deployment process we had always dreamed of.

We had handed our sheet music to the conductor, and the orchestra began to play. But so far, they were playing in a soundproof room. We still needed a way to open the doors and let the audience - our users - hear the music.

### Opening the Doors to the Concert Hall

Our Pods were running on a private network inside the cluster. Nobody on the internet could reach them: an orchestra in a soundproof room. Kubernetes gives you four ways to open the doors, and choosing the wrong one costs money.

#### Service Types and Ingress

- **ClusterIP** is the default: a stable internal address, reachable only from inside the cluster. The intercom. Every service-to-service call, storefront to core-api, core-api to search, used a ClusterIP, and the vast majority of our Services were this type.
- **NodePort** exposes the service on a fixed high port on every Node. A fire escape: useful for a developer poking at a new service, wrong for production, because the client has to know a Node's IP and the port is open on every machine.
- **LoadBalancer** asks the cloud to provision a real external load balancer in front of the service. The main entrance. On AWS each one is an ELB with its own hourly fee and its own public IP, which is fine for one service and absurd for twelve.
- **Ingress** is one LoadBalancer in front of a smart router that reads the HTTP request and sends it to the right ClusterIP by hostname or path. The concierge. One public entrance for the whole cluster, with rules: `mydukaan.io/*` to the storefront, `api.mydukaan.io` to core-api, `/healthz` to nothing. Our Ingress controller was Nginx, the same waiter from Chapter 2, now running as Pods and configured by YAML instead of a file on one box. The Layer-7 routing from Chapter 4 and the strangler map from Chapter 8 both moved into Ingress rules, which is the first time the whole front door of the company was declared in version control.

One YAML file for the Ingress, `kubectl apply`, and the doors opened. The storefront was fifty self-healing Pods behind one address, and a Node dying at 2 AM meant the scheduler moved its Pods and I kept sleeping.

### Running It for Real

The tutorial ends at `kubectl apply`. The next two years were the part the tutorial leaves out, and they are the part that decided whether Kubernetes was a conductor or a second full-time job.

#### EKS, and What the Control Plane Costs

We did not install Kubernetes on our EC2 instances by hand. We used **EKS**, Amazon's managed Kubernetes, which runs the **control plane**, the API server, the scheduler, the etcd database that holds the cluster's entire state, for you, with high availability across three zones, for a flat **$0.10 an hour per cluster**: about **$73 a month**. Our Nodes were ordinary EC2 instances in a **node group** that EKS joined to the cluster. For a team that had just learned the word Pod, paying $73 a month for someone else to keep etcd alive was the best money we spent that year. Running your own control plane is a real skill, and it is a skill you want to acquire later, deliberately, which is exactly what we did when we left the cloud in Chapter 20 and replaced EKS with k3s on our own machines.

The $73 is also the first line of a bill you should learn to read. By the time the edge network in Chapter 16 existed we had a cluster in every region, and seven clusters' control planes were $500 a month before a single Pod ran. Small, until you notice that every cluster also carries its own load balancer, its own NAT gateway for Nodes to reach the internet (another $32 a month plus per-gigabyte fees), and its own monitoring agents. Kubernetes is cheap per Pod and expensive per cluster. Design for fewer, larger clusters than your instincts suggest.

#### Requests, Limits, and an Old Friend

Every container in a Pod should declare two numbers for CPU and two for memory:

```
resources:
  requests: { cpu: "250m", memory: "300Mi" }   # what the scheduler reserves for it
  limits:   { cpu: "1",    memory: "400Mi" }   # the most it is allowed to use
```

**Requests** are what the scheduler uses to decide which Node has room. **Limits** are enforced by the kernel. CPU over the limit is throttled: the Pod gets slow. Memory over the limit is fatal: the kernel's OOM killer kills the container, Kubernetes reports the Pod as `OOMKilled`, and restarts it, the 512MB Droplet of Chapter 1 in a new costume. The cure was the same: measure the real footprint of two Gunicorn workers with the catalog cache warm, set the limit at that plus 30 percent, and set the request close to the limit so the scheduler never packed Pods onto a Node that could not hold them all at once. A Pod with no limits is a Pod that can take down its Node; a Pod with requests far below its real usage is a lie to the scheduler, and the scheduler believes you.

#### The HPA, Tuned

The **Horizontal Pod Autoscaler** is the thing that turns "50 replicas" into "as many as we need":

```
minReplicas: 10
maxReplicas: 150
metrics: [{ type: Resource, resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } } }]
```

Keep the average CPU of the storefront Pods at 70 percent of their request; add Pods when it is higher, remove them when lower, never fewer than ten or more than a hundred and fifty. Two tunings mattered. The **scale-down stabilisation window**, which we set to five minutes, so a brief lull did not shed Pods that the next spike would need thirty seconds later. And the **Cluster Autoscaler** alongside it, because the HPA can only place Pods on Nodes that exist; when it asked for Pods the Nodes could not hold, the Cluster Autoscaler asked AWS for more Nodes, which took two to three minutes to arrive. Chapter 14 is about the day that was not fast enough.

#### Probes, and the Deploy That Never Went Down

The `/healthz` endpoint from Chapter 10 became two probes with very different jobs.

- The **readiness probe** answers "can this Pod take traffic right now?" A Pod that fails it is removed from the Service's endpoints and gets no requests, but is left alone. This is what makes a rolling deploy zero-downtime: a new Pod receives nothing until it says it is ready, and an old Pod is drained before it is killed.
- The **liveness probe** answers "is this process alive at all?" A Pod that fails it is killed and restarted.

![Figure 13.2: Readiness and liveness. A Pod that fails readiness is removed from the Service and left running; a Pod that fails liveness is killed and restarted.](figures/fig-13-2.svg)


We got the second one wrong once, in a way almost everyone does. Our `/healthz` checked the database connection, and we used it for both probes. The primary hiccupped for forty seconds. Every storefront Pod's liveness probe failed at once. Kubernetes dutifully killed and restarted all fifty of them, simultaneously, during which there was no storefront, and the restarted Pods came up, could not reach the database either, and were killed again. A forty-second database blip became a six-minute outage, manufactured by the health check. The rule afterwards: **liveness checks only the process itself** (can it answer HTTP?), **readiness checks its dependencies**. A Pod that cannot reach the database should stop taking traffic, not be executed for it.

The rolling update itself got two numbers: `maxSurge: 25%` (how many extra Pods may exist during the roll) and `maxUnavailable: 0` (never fewer than the desired count serving). With readiness probes honest and `maxUnavailable` at zero, the deploy that Chapter 6 made boring finally became invisible. A **PodDisruptionBudget** of `minAvailable: 80%` completed it, so that a Node being drained for an upgrade could never take more than a fifth of the storefront offline at once.

#### Configuration, Secrets, and Who Can Do What

The `.env` files from Chapter 6 became **ConfigMaps** for the ordinary settings and **Secrets** for the credentials, mounted into Pods as environment variables, so the container image stayed identical across staging and production and only the mounted values changed. Two warnings the documentation understates. A Kubernetes Secret is base64-encoded, not encrypted, and anyone who can read Secrets in the namespace can read your database password; we turned on encryption at rest for etcd and restricted who could read Secrets with **RBAC** roles, so that a developer's `kubectl` could see Pods and logs and could not see credentials. And namespaces are not a security boundary by default; a Pod in one can talk to a Pod in another unless a **NetworkPolicy** says otherwise, which, for the payment service, one did.

#### What a Week of Learning Did Not Teach

I said I locked myself in a room for a week. The week taught me the vocabulary. The following things each took an incident:

- **Image pull time is deploy time.** A fifty-Pod rollout pulling a 1.1GB image on every Node is slow and hits the registry's rate limits; the 210MB image from Chapter 10 was not vanity.
- **DNS inside the cluster is a service with its own limits.** Every Service lookup goes through CoreDNS, and at a few thousand requests a second per Node it fell over until we gave it more replicas and a node-local cache. "The database is down" turned out, twice, to be "the Pods cannot resolve the database's name."
- **Logs and metrics are not included.** A dead Pod's logs vanish with it unless something shipped them off the Node first. Prometheus for metrics and a log shipper on every Node were not optional add-ons; they were the only way to know what happened to a Pod that no longer exists. That is a chapter of its own, Chapter 21.
- **`kubectl rollout undo` is the rollback from Chapter 6, delivered.** One command, back to the previous ReplicaSet, in under a minute. We used it more often than I would like to admit and were grateful every time.

The conductor was real. It also had to be fed, housed and understood, and the next chapters are about what we built on top of it, and what happened the night more people showed up to the concert than the hall had ever held.

## Chapter 13: Key Takeaways

- **Kubernetes is a reconciliation loop: you declare the desired state in YAML and the control plane closes the gap forever. Self-healing, scheduling, rolling updates and service discovery are all consequences of that one idea.**
- **Use a managed control plane (EKS at ~$73/month per cluster) until running etcd is a skill you have chosen to acquire. Then remember every cluster also carries a load balancer, a NAT gateway and agents: prefer fewer, larger clusters.**
- **Set resources.requests and limits on every container. Memory over the limit is OOMKilled, the Chapter 1 killer per Pod; requests far below real usage are a lie the scheduler believes.**
- **HPA on CPU utilisation (~70%) with a 5-minute scale-down window, plus the Cluster Autoscaler for Nodes. New Nodes take 2–3 minutes; Chapter 14 is what that costs.**
- **Readiness checks dependencies; liveness checks only the process. A liveness probe on the database turns a 40-second blip into a cluster-wide restart loop.**
- **maxUnavailable: 0, honest readiness probes and a PodDisruptionBudget are what make a rolling deploy actually zero-downtime. kubectl rollout undo is the one-minute rollback.**
- **Expose one Ingress, not one LoadBalancer per service. ClusterIP for everything internal; NodePort only for debugging.**
- **Secrets are base64, not encrypted: enable etcd encryption and restrict them with RBAC. Namespaces are not a network boundary without a NetworkPolicy.**
- **CoreDNS, image pull time and log shipping are production problems the tutorial skips; each will cost you an incident if you do not plan for them.**

### Interlude: The Quest for Ludicrous Speed

We had rebuilt our company's engine from the ground up. We had gone from a single, sputtering server to a resilient, self-healing, and scalable orchestra of containers managed by Kubernetes. We had solved the problems of stability, consistency, and workflow. We had built a fortress, and we were confident it could withstand any storm.

The chapters that follow are about what happens next. It's about the moment an unexpected hurricane hit our fortress, and the surprising reason it remained standing. It's the story of how we discovered that the secret to surviving a tidal wave isn't a bigger wall, but a better coastline.

## Chapter 14: The Shark Tank Effect: A Trial by Fire

In the Indian startup ecosystem, there is no greater, more terrifying, and more coveted event than the "Shark Tank Effect." When a small business is featured on the massively popular TV show *Shark Tank India*, their website traffic doesn't just increase; it experiences a near-vertical surge of hundreds of thousands of curious viewers in a matter of minutes. It is the ultimate trial by fire for any e-commerce platform.

We thought our new Kubernetes cluster was ready for it. The truth is, no centralized system ever could be.

### The Impossible Spike

It was a quiet weekday evening in the first season of *Shark Tank India*, early 2022. The on-call engineer was handling a few minor alerts. At 9:45 PM, the message dropped into our company Slack: "**GUYS! JAIN SHIKANJI IS ON SHARK TANK RIGHT NOW!**" Jain Shikanji, a lemonade brand from Modinagar with a hundred-year-old recipe and a Dukaan store, was on national television, and the founder had just said the store's name out loud.

Everyone immediately opened our Grafana monitoring dashboard. We were all looking at the same graph: "Concurrent Users." The line, which had been hovering around a few hundred, suddenly became a vertical wall. It shot past 10,000, then 30,000, then 50,000, peaking at an astonishing **80,000 concurrent users**.

![Figure 14.1: The Shark Tank spike. Requests per second rise from near zero to about 10,000 in under a minute while the HPA replica count barely moves: seven Indian PoPs each absorbed about 1,400 requests a second, so no cluster neared its 70 percent CPU threshold.](figures/fig-14-1.svg)


A nervous silence fell over Slack. In our heads, we were all doing the math. Our storefront-service was running on 10 Pods. Even with our best optimizations, there was no way those 10 Pods could handle 80,000 simultaneous users. We were all watching the "Pod Count" graph, waiting for our Horizontal Pod Autoscaler to kick in and start its heroic scaling.

But a strange thing was happening. The user traffic was at an impossible peak, yet the CPU on our 10 Pods in Mumbai was only slightly elevated. The HPA, seeing that the CPU wasn't hitting its 70% crisis threshold, was barely adding any new Pods. The site remained lightning fast. There were no alerts. Nothing was breaking.

A senior engineer broke the silence in Slack: "I don't understand. The math doesn't add up. How are 10 pods serving 80,000 concurrents without melting? The HPA hasn't even had time to react yet. What is going on?"

He was right. We all felt it. The fortress was holding, but not for the reason we thought. We had survived, but it felt like we had accidentally discovered a secret superpower we didn't know we possessed.

#### The Limits of Reactive Autoscaling

To understand the mystery of that night, you first need to understand why our planned defense, the HPA, would have failed.

A typical autoscaling loop, like the one used by Kubernetes HPA, is **reactive**. It doesn't anticipate traffic; it reacts to its effects. The process has several steps, and each step takes time:

- **Metric Collection:** A component called the Metrics Server scrapes data (like CPU usage) from all the Pods. This doesn't happen in real-time; it happens on a set interval, usually every 15 to 30 seconds.
- **Detection & Decision:** The HPA controller analyzes this data. It sees the CPU has spiked and calculates how many new Pods are needed to bring the average back down to its target. This step is fast, but it can only happen *after* the metrics have been collected.
- **Pod Spin-up:** This is the slowest part. Kubernetes has to schedule the new Pods onto available Nodes. The Node then has to pull the Docker image (which can take time) and start the container. Finally, the application inside the container needs to boot up and become "ready" to serve traffic.

The total time from the initial traffic spike to new Pods actually serving users can easily be **two to five minutes**.

**Why the HPA Fails Against a "Flash Flood"**

The "Shark Tank Effect" is not a rising tide; it is a tsunami. The traffic goes from near-zero to its absolute peak in less than 60 seconds.

- **Analogy:** Reactive autoscaling is like noticing it has started to rain heavily and deciding to build an extension on your house to keep everything dry. By the time you've laid the foundation, the flash flood has already swept through your town.

By the time the HPA could have scaled our cluster from 10 Pods to the 150 it would have needed, the initial, crushing wave of 80,000 users would have already overwhelmed and crashed the original 10 Pods a dozen times over.

So, if the HPA was too slow to be the hero, what saved us?

The reason we survived was not because our central Kubernetes cluster in Mumbai scaled in time. It survived because **the vast majority of that 80,000-user load never even reached our central cluster.**

It was absorbed and served by a highly scalable, massively distributed **edge network** we had already built for a completely different reason: the quest for ludicrous speed. This network acted like a shock absorber, distributing the force of the tsunami across many smaller locations before it could ever reach our main city. The story of *how* and *why* we built that network is the next two chapters of our journey.

#### The Arithmetic of the Night

Before the story moves on, here is the arithmetic that the senior engineer could not make add up at 9:50 PM, worked out the next morning, because it is the arithmetic every engineer should be able to do for their own system before television does it for them.

**What 80,000 concurrent users actually ask for.** Concurrency is not requests per second. A viewer who opens the store looks at it, scrolls, taps a product, maybe adds it to the cart. Across a few minutes that is perhaps one page request every eight to ten seconds per person. 80,000 people at that rate is roughly **8,000 to 10,000 page requests a second**, plus the images, which were the CDN's problem (Chapter 12), not ours.

**What one Pod could serve.** A storefront page whose catalog is in Redis (Chapter 7) is a cache read, a template render and a response, no database. Measured, a single storefront Pod with two Gunicorn workers sustained about **400 to 500 of those a second**. Ten Pods: **4,000 to 5,000**. For a centralised system, the math is damning: half the required capacity, and the other half arriving two to five minutes later via the HPA, which is to say after the segment had ended.

**What actually happened.** Shark Tank's audience was in India, so the traffic did not spread around the world; it spread around India. Our Anycast address (Chapter 17 explains how) was announced from **seven locations inside the country**, and the internet's own routing sent each viewer to the nearest one: Delhi viewers to Delhi, Bangalore to Bangalore, Mumbai to Mumbai. Ten thousand requests a second became seven streams of fourteen hundred, each landing on a cluster that already had Jain Shikanji's catalog warm in its local Redis (the Kafka pipeline from Chapter 9 had put it there, and the first viewer in each city had refreshed it). Fourteen hundred requests a second is three Pods' worth. Every regional cluster had ten. Nothing reached 70 percent CPU. The HPA had nothing to do, and was right.

**The part that was not distributed.** Writes. Every order placed that night went to the single primary database in Mumbai, because, as Chapter 8 explained, we never distributed the transaction. A few thousand people ordered lemonade in fifteen minutes. The primary, which had survived Diwali, handled that without noticing. But it is the honest limit of the design: the read path scaled with geography, and the write path scaled with one machine. If eighty thousand people had all tried to *buy* in the same minute, this chapter would have a different ending, and Chapter 19 is where that limit finally gets addressed.

#### What We Changed Afterwards

Surviving by accident is not a strategy, so the week after, three things changed.

- **A pre-warm playbook.** Shark Tank is scheduled television, and a seller knows weeks in advance that they will be on it. We asked them to tell us. When they did, two hours before airtime the storefront Deployment's `minReplicas` was raised in every Indian region, the seller's catalog was deliberately refreshed into every regional cache, and the CDN was warmed with their images. The HPA's weakness is that it reacts; a calendar does not have to.
- **Headroom as policy.** The regional clusters already ran with capacity to spare, because the edge network had been sized for latency rather than load. We made that explicit: every region carries at least **three times** its normal peak in idle storefront capacity, always, and that headroom is a line item we defend in budget meetings. It is cheaper than one outage on national television.
- **A load test that looked like television.** We built a test that reproduced the shape of the night, zero to peak in sixty seconds against one store, and ran it against staging every quarter. The first run found that the order endpoint fell over at a third of the storefront's capacity, which is exactly the limit described above, and gave us the number we carried into Chapter 19.

The Jain Shikanji incident was a watershed moment for us. It was an accidental discovery of our platform's hidden power. But that power wasn't an accident at all. It was the direct result of a deliberate and obsessive quest we had embarked on months earlier. A quest to solve a problem that had nothing to do with traffic spikes, and everything to do with our biggest global competitor.

This is the story of how we declared war on Shopify, and how we decided to make speed our single most important feature.

## Chapter 14: Key Takeaways

- **Reactive autoscaling takes 2 to 5 minutes end to end: metrics scrape (15–30 s), decision, scheduling, image pull, boot, readiness. A flash crowd peaks in under 60 seconds. The HPA cannot save you from a TV spot.**
- **Pre-provision N× peak; autoscaling adds capacity in minutes, a flash crowd peaks in under one.**
- **Concurrency is not requests per second. 80,000 viewers refreshing every 8–10 seconds is ~10,000 requests a second; measure what one Pod serves on the cached path (ours: 400–500 rps) and the capacity gap is arithmetic, not a mystery.**
- **Distributing traffic geographically divides a spike before any cluster sees it. Seven Indian locations turned 10,000 rps into seven streams of 1,400, each three Pods' worth, each landing on a warm local cache.**
- **The read path scales with geography; the write path scales with one primary. Know which of your endpoints is which, and load-test the write path to the shape of your worst night.**
- **Scheduled spikes get scheduled capacity. Raise minReplicas, refresh the caches and warm the CDN two hours before a known event. A calendar reacts faster than any autoscaler.**

## Chapter 15: The War on Shopify: Performance as a Feature

By this point, Dukaan was a well-known name in the Indian market. We were growing fast. But to attract larger sellers and expand internationally, we were constantly being measured against the global titan of e-commerce: **Shopify**.

Suumit, my co-founder, was obsessed. He would spend his days and nights signing up for Shopify trials, analyzing their stores, and talking to merchants who used both platforms. He was searching for a weakness, a crack in their armor.

One night, he called me, buzzing with the energy of a general who has just found the enemy's secret weakness.

"Subhash, I've found it," he said, his voice a low, excited hum. "I know how we can win. Their stores are slow here. Really slow. A typical Shopify store takes three, sometimes four seconds to load for a customer in India."

He was right. Shopify's infrastructure was primarily based in North America. For their core market, it was fast. But for a customer in Delhi or Bangalore, every request had to make a journey halfway across the world and back.

"This is our opening," Suumit continued. "We can't out-feature them right now, they have a 10-year head start. But we can be faster. Not just a little faster. What if we could be *instantly* fast, everywhere in the world? That's a feature no one can ignore."

That conversation changed everything. Our company's mission shifted. We were no longer just building an easy-to-use e-commerce platform. We were on a quest to build the fastest e-commerce experience on the planet. To do that, I first had to understand the fundamental physics of our new enemy: **latency**.

#### The Physics of the Internet

Why was a Shopify store hosted in the US slow in India? The answer has less to do with server power and more to do with the laws of physics.

**Concept: Latency is the Real Bottleneck**

When you measure how long a website takes to load, you're measuring two things:

- **Processing Time:** How long the server takes to think, query the database, and build the page.
- **Network Time:** How long it takes for your request to travel to the server, and for the server's response to travel back to you.

We had spent all our time so far optimizing the processing time. But the network time is governed by a hard, unbreakable physical limit: the **speed of light**.

Data on the internet travels through fiber optic cables at roughly two-thirds the speed of light. The distance from Mumbai, India, to a data center in Virginia, USA (a major hosting hub), is about 13,000 kilometers. A round trip for a single packet of data is 26,000 km.

Let's do the math:

- Speed of light in fiber: ~200,000 km/second
- Round Trip Distance: 26,000 km
- Minimum Theoretical Time: 26,000 km / 200,000 km/s = 0.13 seconds or **130 milliseconds (ms)**.

This is the **Round Trip Time (RTT)**. 130ms is the absolute fastest a single conversation between your browser in India and a server in the US can ever be.

But loading a secure webpage isn't one conversation; it's a series of them that must happen in order:

- **DNS Lookup:** "What's the IP address for this domain?" (1 Round Trip)
- **TCP Handshake:** "Hello server, I'd like to start a connection." (1 Round Trip)
- **TLS Handshake:** "Let's establish a secure, encrypted connection." (1 or 2 Round Trips, depending on TLS version)
- **HTTP Request:** "Okay, now please send me the actual webpage." (1 Round Trip)

Just to get the first byte of the HTML page, a user in India had to wait for four or five round trips.

> 4 or 5 round trips \* 130ms/trip = 520 to 650ms

This meant a Shopify store hosted in the US was guaranteed to have a 520 to 650ms delay for an Indian user before anything even started to appear on the screen. And that's before accounting for network congestion and the time it takes to download all the images, CSS, and JavaScript files. The 3-4 second load times were inevitable. It was a tax imposed by physics.

We couldn't make the speed of light faster. We couldn't move our users closer to Shopify's servers. So, we decided to do the only other thing possible.

We would move our servers closer to our users. Everywhere. At the same time. We were about to enter the world of **Edge Computing**.

### The Evidence and the Smoking Gun

We had a theory, rooted in the laws of physics, that our biggest competitor had a critical weakness. But a theory isn't enough. To justify a massive engineering effort and a company-wide shift in strategy, we needed cold, hard data. We needed to prove it.

So, we went public. In a series of posts on X (formerly Twitter), I laid out our argument for the entire world to see. I made a bold, direct claim: **"Shopify has a SERIOUS performance problem."**

**The Evidence: The Top Indian Brands**

We didn't just make claims; we showed our work. We took four of the top, most respected D2C brands in India, all running on Shopify, and put them to the test: **boAt, Bummer, Urbanmonkey, and Hammer**.

We ran their homepages through standard performance analysis tools from an Indian test location. The results were clear and consistent: slow load times, poor performance scores, and a sluggish user experience.

Our public campaign started to get attention, and it even drew a response from Shopify's own Director of Performance Engineering, Colin Bendell. He dismissed our findings, attributing the slowness to a common scapegoat: "**Shouldn't be these days, most common issue is 3P content**" (third-party content).

He was suggesting the problem wasn't Shopify's platform, but the seller's own apps, analytics scripts, and marketing tags. It was a plausible explanation, and it put the blame back on the merchants. But we knew he was wrong, and we were determined to prove it.

**The Smoking Gun: The Canada vs. India Test**

To disprove the "3P content" theory, we designed a simple but devastating experiment. We took the same stores - boAt and Bummer - and ran the performance tests again. But this time, we ran two tests for each store side-by-side, changing only a single variable:

- **Test A:** Location set to **India**.
- **Test B:** Location set to **Canada**, Shopify's home turf.

The results were night and day. As I showed in my tweet, Bummer's store in Canada was no longer a bummer - it was fast. The boAt store flew. The third-party content - the scripts, the apps, the widgets - was identical in both tests. The only thing that changed was the physical location of the user.

This was our smoking gun. The problem wasn't the sellers' apps. The problem was Shopify's core infrastructure. It was fast in Canada and slow in India.

#### TTFB Is the Smoking Gun

The crucial metric that exposed the truth was the **TTFB**, or **Time to First Byte**.

TTFB is a pure measure of a server's responsiveness and the network latency between the user and that server. It's the time that passes from the moment your browser asks for a webpage to the moment it receives the very *first byte* of the HTML document. This measurement happens *before* your browser starts downloading large images or executing any of that heavy third-party JavaScript.

Our tests revealed the shocking truth from my tweets:

- The TTFB was **7x higher for boAt** in India compared to Canada.
- The TTFB was **3x higher for Bummer** in India compared to Canada.

As I demonstrated publicly, if you opened the boAt website in India and looked at the "Network" tab in your browser's developer tools, you would see the main document request taking over **1.06 seconds**. A one-second wait, just for the server to send back the first tiny piece of a 98KB text file!

This was the "speed of light tax" in action, and the thread then did something the performance tests alone could not: it showed *where* the page was coming from.

**The Header That Gave It Away**

Every response from a Shopify store carries headers from Cloudflare, the CDN in front of it. One of them read:

    cf-cache-status: Dynamic

That single word means the page was not served from the Cloudflare edge near the visitor. Cloudflare passed the request through to Shopify's origin and waited. The next header said where the origin was: `gcp-asia-southeast1`, Google Cloud's codename for its **Singapore** data center. Shopify had no infrastructure in India at all. Every Indian shopper on every Indian Shopify store was being served from Singapore, and every one of their pages made that round trip before a single byte appeared.

Now the arithmetic turns uncomfortable for a different reason. Mumbai to Singapore is about 70 milliseconds round trip. The measured TTFB was 1,060. The ocean accounts for perhaps a fifth of the wait; the rest, roughly 900 milliseconds, was spent *inside* Shopify, generating the page. Google's own documentation lists the causes of a high TTFB: infrastructure that cannot handle the load, servers without enough memory, unoptimised database tables, suboptimal database configuration, and only then latency. Every item on that list is a chapter of this book, and every one of them is fixable. The thread's unkind summary: a decade-old system, slow at the origin and far from the user, with a CDN in front of it that cannot cache the only thing that matters.

**The Same Store, Our Infrastructure**

The obvious objection was that our stores were small and theirs were big. So we answered it directly: we rebuilt the boAt homepage, the same page and the same code, on Dukaan's infrastructure and published the link. It served in **70 milliseconds**, from India and from everywhere else we tested, against 1,060 on Shopify. Same design, same product count, ten to fifteen times faster. A Dukaan store's own homepage served in **57 milliseconds** from India and under **65 milliseconds** worldwide, for a fully dynamic page on a platform with hundreds of thousands of stores and millions of pages.

![Figure 15.1: The same shopper, two request paths. A Shopify store passes through Cloudflare (cf-cache-status: Dynamic) to its Singapore origin and back in 1,060 ms; a Dukaan store is built at the nearest Indian PoP in 57 ms.](figures/fig-15-1.svg)


**Shopify's Own Evidence**

The strongest witnesses for our case worked at Shopify. Colin Bendell, the same director who had dismissed the finding, had written that when a store improves the speed of its first page by 10 percent, conversion rises by about 7 percent. Ilya Grigorik, also at Shopify, had written the standard textbook on browser networking, and in it cites Mike Belshe's 2010 study: doubling a user's bandwidth barely changes page load time, while reducing latency improves it almost linearly. Latency is the bottleneck. Two of the best performance engineers in the world knew this, had published it, and worked for a company that could do nothing about it, because the fix is not a faster server. The fix is a nearer one.

**Why It Matters More in India**

The thread ended with the reason this was not an academic argument, drawn from a sample of **22 million** Indian D2C shoppers in our own data. **92 percent** shopped on mobile, most of them on low-end Android phones, often from small towns, on slow and unreliable connections, with very short attention spans. And the most common "browser" was not Chrome. It was **Android WebView**: the embedded browser that opens when someone taps an ad inside Facebook or Instagram, where the most prominent button on the screen is the one that closes it. A D2C brand in India buys a click, the page starts loading inside WebView over a 3G connection, and the shopper's thumb is already hovering over "close." There is no budget for a one-second first byte. We cannot fix India's internet speeds. We can put the server a hundred kilometres away instead of three thousand, and at that distance a slow phone on a slow network still gets a page before the thumb moves.

#### What Edge Computing Is

We had found the crack in Goliath's armor. The problem was distance. The solution, therefore, had to be to eliminate that distance.

You can't beat the speed of light. But you can cheat. You can shorten the race.

This is the core principle of **Edge Computing**.

Edge computing is an architectural approach that, instead of processing data in a centralized cloud (like a single data center in North America), moves the computation and data storage as close to the physical location of the user as possible.

Instead of one giant, central brain in one country, you build a network of smaller, synchronized "mini-brains" (or **edge nodes**) in dozens of cities all over the world. When a user in India tries to access your service, they don't talk to the main brain in America. They talk to the local mini-brain in Mumbai or Delhi.

Shopify's architecture was centralized. Ours would be distributed. They forced the user to travel to the server.

We would bring the server to the user. This was the foundational idea behind the Dukaan Global Edge Network.

#### What the Thread Did Not Say

Two honest footnotes, because the thread was marketing as well as engineering.

Third-party content *does* slow pages down, and Colin was not wrong that it is the most common problem on most Shopify stores. He was wrong that it explained ours, because the Canada test held the third-party content constant and the gap remained. A fair reading is that Shopify stores in India suffered from both, and Shopify could only fix one of them. Our storefronts at the time were built with React and server-side rendered with Next.js, which has its own limits on how small and fast a page can be made, and the thread admitted as much: the team was already working on a storefront framework built around nothing but speed, with a target that sounds absurd until you know the physics. A TCP connection can send about ten packets, roughly 14 kilobytes, before it has to wait for the first acknowledgement from the other side. A page that fits in a single 1,500-byte packet arrives in one trip. That was the job description we set ourselves, and it is the reason the storefront you see today looks the way it does.

And the thread's central claim, "we built that technology from the ground up: hardware, software, IP address space and BGP routes, to deliver under 5 milliseconds of latency and under 75 milliseconds TTFB across India," was true, and the next three chapters are what it cost to make it true.

## Chapter 15: Key Takeaways

- **Light in fibre travels about 200,000 km/s. Mumbai to Virginia and back is 26,000 km, so 130 ms per round trip is a floor no server upgrade can lower.**
- **A first byte over HTTPS costs four or five round trips (DNS, TCP, one or two for TLS depending on version, the request). Across an ocean that is 520 to 650 milliseconds before a single pixel renders.**
- **TTFB isolates infrastructure from the page. The same store with the same third-party scripts measured 7× slower in India than in Canada; the only variable was where the user stood.**
- **Read the response headers. cf-cache-status: Dynamic means the CDN forwarded the page to the origin, and the origin header tells you which continent it came from.**
- **Of a 1,060 ms TTFB from Singapore, the ocean was ~70 ms. The rest was the origin. Distance and slow servers compound; fix both.**
- **Doubling bandwidth barely changes page load; cutting latency improves it almost linearly (Belshe 2010, Grigorik 2013). Speed is a distance problem.**
- **In India 92% of shopping is mobile, the dominant browser is Android WebView with a close button, and the connection is slow. The latency budget for a first byte is tens of milliseconds, not hundreds.**
- **A TCP connection sends ~10 packets (~14 KB) before waiting for an acknowledgement. Pages designed to fit that window arrive in one round trip.**

## Chapter 16: Our Global Brain: Designing the Dukaan Edge Network

We had declared war on latency. Our mission was to build an e-commerce platform that was not just fast, but *instantly* fast, for every user on Earth. We knew the theory was sound: we had to move our servers closer to our users.

But this was no longer about adding a simple CDN for images. This was about moving our entire storefront application: the compute, the logic, and the database itself - to the edge. It was the most ambitious, complex, and audacious engineering project we had ever undertaken. It was our moonshot.

### The Whiteboard, Again

The project started with me and two of our senior engineers in front of a giant whiteboard. We were trying to answer a deceptively simple question: "What would the perfect, fastest possible architecture for a global e-commerce platform look like?"

The answer we sketched out was radical. We would deploy independent copies of our entire storefront application and its database in multiple AWS regions around the world: Mumbai for South Asia, Frankfurt for Europe, Singapore for Southeast Asia, Ohio for North America, and so on.

When I took this plan to Suumit, he immediately saw the business implications.

"This is amazing," he said, "but wait. Copies of the *database*? In every region? Won't that be a complete nightmare to keep in sync? And running this many servers all over the world... won't that cost us a fortune?"

He had put his finger on the two core challenges: **data consistency** and **cost**. Then he asked the question everyone asks, and the one I had to answer before any of the rest made sense: "Why can't we just use a CDN for this? Or those edge-function things? Why do we need our own database in nine places?"

### The Maggi Delivery Network

Here is how I answered him, and it is the explanation I am proudest of in this book, because it is the one that made Suumit stop asking why we needed nine data centers and start asking how soon.

You know Maggi. There is the **packet**, and there is the **cooked plate**. Order a packet of Maggi on Zepto and it is at your door in ten minutes. Order a plate of cooked Maggi from anywhere, and it is thirty minutes if you are lucky, because somewhere a restaurant has to boil water, open the packet, cook it, and send it. Nobody on earth has solved cooked Maggi in ten minutes. Not in India, not anywhere. And Maggi is the simplest food there is: hot water and a packet.

**The packet is static content. The cooked plate is dynamic content.** That one sentence is the whole of Chapters 12 to 16.

![Figure 16.1: The Maggi Delivery Network. A packet keeps for months and can sit in a warehouse near you (static content, the CDN); a cooked plate goes cold in minutes and must be made nearby (dynamic content), so the kitchen moves to the neighbourhood too.](figures/fig-16-1.svg)


Now think about how Zepto does the packet. A packet is a packet, whether it is Maggi or a network packet; the physics is the same. Someone has to carry it to you. The **road** is the network. How wide the road is, how many riders can travel it at once, is the **bandwidth**, and neither Zepto nor I control the road; the city built it, or the telecom did. The **vehicle** the rider uses is the **page size**, and I do not control that either: one seller has five products and a tiny page, another insists on three hundred, and if I tell him not to he tells me I am mad. Traffic conditions, the weather, the potholes: that is the state of the internet between you and me, and nobody controls that. Of all the things that decide how fast the packet reaches you, there is exactly one that Zepto and I both control: **the distance**. Same road, same packet, same rider: from one kilometre away or from three thousand, which arrives first?

That is why Zepto is fast. They put a warehouse within a kilometre and a half of everyone. They are not a grocery company. They are a CDN, a real one, made of dark stores. I would call it the **Maggi Delivery Network**. And how do they know what to stock in each warehouse? The same way a cache does: **by demand.** Where people order more Maggi, keep more Maggi; if something is not there, it is there next time. That is how every FMCG network on earth works, and it is exactly how a CDN edge fills itself with the images people actually request. The country runs on a pull-based cache and nobody calls it that.

This is also why bandwidth, the thing everyone brags about, matters so little for the speed of a website. Build a ten-lane highway. Make it perfect. If the packet has to come from Singapore, it still has to cross the ocean, change vehicles five times and sit on a ship. A wide road does not shorten the trip. Distance does. A CDN is Zepto for packets, and Chapter 12 was us building one.

But Zepto delivers packets. **The plate is the problem.**

A cooked plate of Maggi has a shelf life of minutes. So does a store page. The product name, the price, the stock count, the offer that ends at midnight: in cache terms, the **TTL** of a storefront is one, two, three minutes at most before something on it may have changed. You can keep the plate warm, and that is what **cache warming** is, but the longer you keep it warm the more it costs you and the worse it gets. The reason nobody can deliver cooked Maggi in ten minutes is that you would need a pot of water boiling in every neighbourhood, all the time, with no idea where the next order is coming from, and someone standing there to cook. Zomato is trying, with pre-prepared food: that is keeping it warm, and anyone who has eaten pre-prepared biryani knows what "keeping it warm" does to biryani. In my world that pre-prepared plate is a cached HTML page, and the longer I keep it the staler it gets, until a customer pays a price that changed an hour ago.

The companies that sell "edge computing" will tell you they have solved this: put a small function at the edge, in every city, and cook the page there. Cloudflare Workers, Lambda@Edge. Read their own documentation and look at the first example: redirect a URL; modify a header. Small things. Rendering a full storefront page, with a catalog and prices and inventory and a theme, is not a small thing, and the runtimes were built for small things. But that is not even the real problem. The real problem is that **to cook the plate you need the ingredients.** A page needs data. If the data is in Mumbai, the edge function in Chennai still has to call Mumbai, once for simple pages and five times for complex ones, and you have moved the cook without moving the kitchen. The edge key-value stores that come with these platforms are eventually consistent in ways that break a price; the distributed databases that are not have a handful of regions, and in India that is one, in Mumbai. Wherever the function runs, the ingredients are in one place.

So we stopped trying to deliver the plate faster and built a **kitchen with a stocked pantry in every neighbourhood.** Application servers and a copy of the database, together, in every region, so that when a request arrives in Chennai the page is cooked in Chennai from ingredients in Chennai, fresh, with nothing kept warm, and the request never crosses the ocean. That is what the Dukaan edge network is: not a CDN for the packet, but the restaurant itself, replicated, with the Kafka pipeline from Chapter 9 restocking every pantry the moment a seller changes a price. A full storefront page, dynamic, personalised, current, in **50 to 65 milliseconds**, because the request travels a hundred kilometres and back instead of a continent.

And it is why we have seven locations in India alone, when the big clouds and the big CDNs have one each, in Mumbai. A country of a billion and a half people is not one neighbourhood. People told me I was crazy to want seven. I think the question is why anyone selling to India has one.

The plan was ambitious and fraught with technical risk, and we were betting that the performance gains would justify the complexity. I was convinced they would. But a kitchen in every neighbourhood raises two questions before anything else: how does a customer find the nearest one, and how does every pantry stay stocked with today's prices? The rest of this chapter is those two answers.

### One Address, Nine Kitchens

If we have a server in Mumbai and another in Frankfurt, how does a user's browser in Germany know to connect to the Frankfurt server? We couldn't ask our sellers to tell their German customers to go to a different URL. We needed one single, global address that would intelligently route users to the nearest location. The magic that makes this possible is called an **Anycast IP**.

**Concept: Anycast IP - The Global Pizza Chain**

Normally, an IP address on the internet is **Unicast**. This means one IP address leads to one specific machine in one specific location.

**Anycast** is different. With Anycast, we can announce the **exact same IP address** from multiple data centers around the world, all at the same time.

- **Analogy:** Think of a global pizza chain like Domino's. They could have one single, global phone number: **1-800-DOMINOS**.
  - When you dial that number from your phone in Mumbai, the global telephone network is smart. It doesn't connect you to a call center in America. It looks at your location and automatically routes your call to the nearest call center, right there in Mumbai.
  - When a customer in Frankfurt dials the *exact same number*, the network automatically routes them to the Frankfurt call center.
  - The user doesn't need to know where the call centers are. They just dial one simple, memorable number, and the network does the hard work of finding the closest one for them.

An Anycast IP is that global phone number for our application. We acquired our own IP address space (a block of IP addresses that we owned). We then configured our network providers to announce this IP from every one of our chosen AWS regions.

This was a complete game-changer.

- A seller points their custom domain (mycoolstore.com) to our single Anycast IP address just once.
- When a customer in Germany visits mycoolstore.com, the internet's routing protocol (BGP) automatically sends their traffic to our Frankfurt data center.
- When a customer in India visits the exact same domain, their traffic is automatically routed to our Mumbai data center.

It was seamless, automatic, and infinitely scalable. Anycast was our global front door. How we actually got one address to live in nine places, and what it took to own it, is a story of its own, and it gets the next chapter. For now, we had to make sure that behind that door, in every region, there was a fully functional, lightning-fast copy of our storefront ready to serve the user.

### The Regional Brains

Anycast was our magic carpet, effortlessly delivering users from anywhere in the world to the doorstep of our nearest data center. But a user arriving at an empty building is useless. We had to ensure that behind that door in Frankfurt, Singapore, and Ohio, there was a complete, self-sufficient, and lightning-fast copy of our storefront platform, ready to serve their request instantly.

This meant deploying two key components in every single region: the kitchen and the pantry, or, in the words the rest of the industry uses, compute and data.

#### What a Regional Brain Runs

We chose nine AWS regions around the globe to be the home for our new "regional brains": Mumbai as home, Singapore and Sydney for the rest of Asia-Pacific, Frankfurt for Europe, Ohio and Virginia for North America, São Paulo for South America, and two more that came and went as the traffic maps changed. (By the time of the bill in Chapter 20 the count had crept to thirteen, which is its own lesson.) In each location we built a standardized, identical, and completely independent setup, and later, inside India, we went further than any cloud could take us: **seven points of presence** in local data centers in the big metros, because AWS had exactly one region in a country of a billion and a half people, and Chapter 15 had taught us that the distance from Chennai to Mumbai was not nothing.

**Implementation: Independent Kubernetes Clusters**

In each region, we deployed a small, self-contained Kubernetes cluster.

- **Analogy:** If our global network is a franchise, each region was its own independent restaurant. The Frankfurt restaurant had its own kitchen, its own chefs, and its own manager. It did not depend on the Mumbai restaurant to cook its food.
- **Benefit (Fault Tolerance & Isolation):** This independence was the key to a new level of reliability. If the entire AWS Mumbai region were to have a major outage, it would have **zero impact** on our European users. Their traffic would continue to be served seamlessly from our Frankfurt cluster. A DDoS attack aimed at our US infrastructure would be contained to our Ohio cluster, leaving our Asian and European users completely unaffected. Failures were now localized, not global.

**Implementation: Regional Read-Replica Databases**

Having the application servers (the "kitchens") in each region was only half the battle. If a chef in Frankfurt still had to make a slow, 150ms round-trip call to the main library in Mumbai to get a recipe, we would have gained nothing. We had to bring the data to the compute.

In each of the nine regions, alongside the Kubernetes cluster, we deployed **a local PostgreSQL copy of the catalog**.

- **Analogy:** Each franchise restaurant had its own local, perfectly synchronized, read-only copy of the master recipe book. The chefs in Frankfurt could instantly look up any recipe they needed without making a long-distance call to the head office in Mumbai.
- **The Benefit (Sub-Millisecond Latency):** This was the secret to our sub-100ms page load goal. When a user's request hit a Pod in our Frankfurt Kubernetes cluster, that Pod would query its local PostgreSQL replica - a server sitting just meters away in the same data center. The entire database transaction happened with sub-millisecond latency. We had completely eliminated the trans-continental network hop that was killing Shopify's performance.

**What a regional brain actually ran, and what it did not.** It is worth being precise, because the design has one asymmetry that everything else depends on. Each region ran the **storefront**: the Flask service from Chapter 8, its Redis cache from Chapter 7, and a local PostgreSQL copy of the catalog. Every read a shopper could trigger, a store page, a product, a search, a category, was answered entirely inside the region, in single-digit milliseconds. What a region did **not** run was `core-api`: the seller dashboard, the order transaction, payments and inventory stayed in Mumbai, on the one primary, for the reason Chapter 8 gave. When a shopper in Frankfurt tapped "Place order," the storefront Pod in Frankfurt made one call across the world to Mumbai, about 150 milliseconds, and the order was written there.

![Figure 16.2: Read local, write global. Every read is answered inside the shopper's region from the local Redis cache and catalog copy; a purchase makes one 150 ms call to the Mumbai primary, and Debezium and Kafka stream every change back to all nine regions.](figures/fig-16-2.svg)


That trade is the whole design in a sentence: **read local, write global.** Shoppers read a thousand times for every time they buy, so the thousand reads are served next door and the one write pays the ocean. A checkout that takes 150 milliseconds longer than the page before it is invisible to a human. A page that takes 150 milliseconds longer than it needs to, on every tap, is Chapter 15.

We had successfully designed our regional brains. Each one was a self-sufficient pod, capable of serving its local users with incredible speed.

But this created a new, massive, and terrifying problem.

#### Global Data Synchronization

We now had nine perfect, read-only copies of our database scattered across the globe. But the "master recipe book", the single source of truth where sellers made their changes - still lived in only one place: our main master database in Mumbai.

When a seller in India updates a product's price, that change is written to the Mumbai master database. How, then, do we propagate that single change to the eight other catalog copies in Frankfurt, Ohio, Singapore, São Paulo, and Sydney, reliably, in the correct order, and in near real-time?

The simple streaming replication we had used before was not designed for this complex, one-to-many, cross-continental data synchronization. A simple network hiccup could cause one region to fall out of sync, showing stale data for hours.

We had built the distributed brains of our network. Now, we had to build the global central nervous system that would connect them all and ensure they were all thinking in perfect, harmonious unison.

### The Global Nervous System

We had built nine powerful, independent regional brains. But a set of disconnected brains is useless. We needed a way to link them, to ensure that a change made in Mumbai was instantly known and reflected in Frankfurt, Ohio, and Singapore. We needed a global central nervous system.

The tool we chose for this monumental task was one we were already familiar with, but we were about to apply it on a global scale: **Apache Kafka**.

#### Global Data Sync with Kafka

We used Kafka and our Change Data Capture tool, Debezium, to create a real-time, durable, and reliable pipeline for synchronizing data across the planet.

**The Architecture: A Central News Wire**

- **The Producer at the Center:** In our main data center in Mumbai, we connected **Debezium** directly to our master PostgreSQL database. As we learned in Chapter 9, Debezium watches the database's transaction log. For every single change - every new product, every price update, every new store - Debezium would instantly and automatically produce a structured message. These messages were published to a central, high-availability Kafka cluster, also located in Mumbai. This Kafka cluster became the **global source of truth for all changes** happening on the Dukaan platform.
- **The Consumers at the Edge:** In each of our nine regional locations, from Frankfurt to São Paulo, we deployed a small, dedicated consumer service. The only job of this service was to subscribe to the central Kafka cluster in Mumbai and listen for new messages.

**The Data Flow: The Push Model**

The entire system worked like a global news wire service (like Reuters or the Associated Press).

- **Analogy:** The Debezium/Kafka setup in Mumbai is our head office news desk. The moment a news event happens (a seller updates a price), the desk instantly publishes an article to the global wire. Our nine regional "restaurants" are all subscribers to this wire service. Each has a telex machine in the back office. The moment an article is published, it's printed out in near real-time in all nine locations. The local manager (our consumer service) reads the article and updates the local copy of the recipe book (the regional database).

The step-by-step flow was incredibly elegant:

- A seller updates a product's price. The change is written to the master Postgres DB in Mumbai.
- Debezium sees this change in the database's transaction log.
- Debezium produces a message to the product_updates_global topic in our central Kafka cluster.
- The nine consumer services in our edge locations, all subscribed to this topic, receive this message within milliseconds.
- Each consumer then executes an UPDATE command on its own local PostgreSQL copy, and refreshes the regional Redis cache for the affected store in the same breath, so the next shopper in that city gets the new price from memory.

A word on that "local PostgreSQL copy," because it is not what Chapter 5 would lead you to expect. It is not a streaming replica of Mumbai. It is an ordinary PostgreSQL instance that nothing writes to except the regional Kafka consumer, holding only the tables the storefront reads: stores, products, prices, categories, themes. No orders, no payments, no seller accounts. It is a **materialised view of the catalog**, kept current by events, and because the only writer is the consumer, there is no conflict to resolve and no primary to protect. Lose it, and the region rebuilds it from the compacted topic in under an hour, the same way Chapter 11 rebuilt the search index.

Within a second or two, a change made in India was reflected accurately across our entire global network.

**Why not just use Postgres replication for this?** We already had streaming replication working beautifully inside one data center (Chapter 5), so the obvious question is why we did not simply point nine more replicas at the Mumbai primary. The answer is not that Kafka has less lag; a change still takes time to cross an ocean either way, and both systems are eventually consistent. The answer is what happens when things go wrong.

- **Streaming replication couples every replica to the primary.** Each replica holds a replication slot, and the primary must retain every WAL segment until the slowest replica has consumed it. A replica in São Paulo that loses its link for an hour makes the primary in Mumbai hoard an hour of WAL on disk. Enough slow or dead replicas across enough continents and the primary itself runs out of space. The thing meant to protect the source of truth starts endangering it.
- **Kafka decouples them.** Debezium writes each change once into a durable log that is already replicated inside the Kafka cluster. Every region reads that log at its own pace and tracks its own position. A region that falls behind catches up on its own; it exerts no back-pressure on the primary, and nothing it does can hurt Mumbai.
- **A replica copies everything; a consumer copies what matters.** Streaming replication ships every byte of every table. Our edge consumers subscribed only to the topics the storefront needed, products, stores and prices, and skipped the internal tables that no customer page ever reads. Less to ship across the ocean, and the freedom to transform or filter on the way.
- **A log can be replayed.** Bring up a tenth region and it rebuilds itself by reading the topic from the beginning. Fix a bug in the consumer and you re-run it from last Tuesday. A replica can only be rebuilt from a full base backup.

So the lag is the same physics in both designs. The difference is that with Kafka a slow edge is a slow edge, and with native replication a slow edge is a threat to the primary.

**The Benefit: Durability and Guaranteed Delivery** This is why Kafka was so superior to simple database replication. Kafka's log is **durable**. If the network connection to our Frankfurt region went down for five minutes, the Frankfurt consumer would simply fall behind. The messages for it would pile up safely in the Kafka log in Mumbai. When the network came back, the consumer would reconnect and start reading from where it left off, quickly processing all the missed updates. This guaranteed that every region would *eventually* become consistent, and no data would ever be lost in transit.

#### The Shark Tank Mystery: Solved

This distributed architecture was the secret weapon that saved us during the Shark Tank effect. The 80,000 concurrent viewers were in India, so it was not Frankfurt and Ohio that absorbed them; it was the seven Indian points of presence, each with its own storefront Pods, its own Redis and its own copy of Jain Shikanji's catalog, already warm because the Kafka consumer in each city had written it there weeks earlier. The Anycast address sent Delhi to Delhi and Bangalore to Bangalore, and ten thousand requests a second became seven streams that no single cluster even noticed, exactly as Chapter 14's arithmetic showed.

The massive load was shared by independent, smaller systems. No single cluster was overwhelmed. It was a distributed defense against a concentrated traffic surge, and it had been built for a different reason entirely. Our obsession with latency had accidentally created a system with extraordinary headroom, because a network designed so that every user is close to a server is, by construction, a network with far more servers than any one spike can find.

### The Three Pillars of the Edge

Our Global Edge Network was built on three foundational pillars. These weren't just features; they were the strategic advantages that defined our platform and gave us our competitive edge.

#### Pillar 1: Performance - The 100ms Promise

Our war on Shopify was a war on latency, and the edge network was our ultimate weapon. The entire architecture was a symphony of components designed to crush TTFB and deliver near-instant page loads.

- **Co-located Compute and Data:** The most critical decision was to deploy both our **Kubernetes clusters (compute)** and our **PostgreSQL catalog copies (data)**, kept current by Kafka as described above, in each of our nine AWS regions. This is what separated us from a traditional CDN. When a user request hit our Frankfurt edge node, the application container that received the request could query a database sitting just meters away in the same data center. The round trip for data was measured in microseconds, not the 150+ milliseconds of a trans-Atlantic trip. We had effectively eliminated the network as a bottleneck for our application logic.
- **Anycast IP for Instant Routing:** Our **Anycast IP** was the magic that stitched the whole network together. By announcing the same IP address from all nine regions, we let the internet's own routing infrastructure do the hard work. The Border Gateway Protocol (BGP), which powers the internet, automatically finds the shortest network path from a user to one of our edge nodes. This process is incredibly fast and happens before a connection is even established. The user is sent to the fastest possible location without them, their browser, or our application having to do any thinking. We even took the extra step of **owning our own IP space**. This was a crucial, forward-looking decision. It meant that our Anycast IP belonged to Dukaan, not to AWS. If we ever decided to move one of our edge locations from AWS to another cloud or a bare-metal provider, we could do so with zero downtime. Our sellers' custom domains would still point to the same IP; we would just be announcing it from a new location. We were not locked into a single cloud provider.
- **The Kafka Sync Pipeline:** The final piece of the performance puzzle was our **Kafka-based data synchronization pipeline**. It was **event-driven: the edge consumers pull each change within milliseconds**. The moment a seller in Mumbai saved a change, the consumers in all nine edge locations picked it up from our central Kafka cluster almost simultaneously. This proactive approach meant that the data was almost always pre-warmed and waiting at the edge before a user even requested it. We weren't waiting for a cache to expire; we were actively ensuring the edge was always fresh.

The combination of these technologies allowed us to achieve our moonshot goal. From the moment a user clicked a link to the moment their browser started rendering the page (TTFB), the delay was consistently under **65 milliseconds**. The full page, with images delivered from the same regional edge, would load in well under **100 milliseconds**. While our competitors were taking seconds to deliver their sites across continents, we were delivering ours in the blink of an eye. It was a categorical and undeniable performance victory.

#### Pillar 2: Security & Stability - The Global Immune System

When you build a centralized system, you create a single, massive target. A failure in that one location, whether due to a technical fault or a malicious attack, takes down your entire platform. A distributed edge network fundamentally changes this dynamic, creating a more resilient, self-healing system.

- **DDoS Attack Mitigation:** A Distributed Denial-of-Service (DDoS) attack works by flooding a target with so much traffic that it becomes overwhelmed and unavailable. In a traditional architecture, an attack on mydukaan.io would have all its traffic funneled to our central Mumbai servers, quickly overwhelming them.  
  With our edge network, the game changes. The attack traffic is also routed by Anycast. An attack originating from a botnet in Europe would be absorbed entirely by our **Frankfurt edge location**. An attack from North America would hit our **Ohio edge location**. The attack's force is naturally distributed across our global footprint. The malicious traffic is firewalled and fought off at the edge, while our users in Asia, South America, and other parts of the world experience zero performance degradation. The attack surface is spread so thin that it becomes incredibly difficult to take down the entire platform.
- **Fault Isolation and Uptime:** This principle extends beyond malicious attacks. The world of cloud computing is not perfect; data centers have outages. In a centralized model, if the us-east-1 AWS region has a major failure (which it has in the past), any company hosted solely there goes down completely.  
  Our architecture created a series of watertight compartments. If our entire Mumbai cluster were to go offline, our Anycast network would automatically detect this. It would withdraw the route announcement from that location, and within seconds, start re-routing Indian users to the next nearest healthy location, likely Singapore. The user experience might have slightly higher latency (e.g., 60ms instead of 20ms), but the site would **remain online**. This ability to automatically route around regional failures gave us a level of stability and uptime that a centralized system simply cannot achieve.

#### Pillar 3: Scale - The Elastic Coastline

The Shark Tank event was the ultimate proof of our network's incredible scalability. The secret wasn't just that the load was distributed, but that the system had multiple, cascading layers of elasticity.

Let's walk through the exact sequence of events during a massive traffic spike:

- **Layer 1: Global Distribution (The Coastline):** The initial wave of 80,000 users hits our Anycast IP. The internet's routing protocol acts as our first line of defense, spreading this wave across our nine global "beaches." Our Ohio node gets the US traffic, Frankfurt gets the European traffic, and so on. This immediately divides the massive load into smaller, more manageable regional spikes.
- **Layer 2: Intelligent Re-routing (The Overflow Canals):** Let's say the US portion of the traffic is so intense that our Ohio cluster starts to approach its capacity limits. Our intelligent network monitoring detects this. Before the servers are overwhelmed, we can automatically instruct the network to re-route a percentage of new incoming US traffic to the **next nearest healthy location**, which might be our cluster in Virginia or even Toronto. This is our overflow valve. It gracefully degrades performance for a small subset of users (adding maybe 20-30ms of latency) in order to maintain 100% uptime for everyone. It's a system designed to bend, not break.
- **Layer 3: Local Autoscaling (The Expanding Beach):** While all this is happening on the global network level, inside the Ohio cluster, our **Horizontal Pod Autoscaler (HPA)** is now hard at work. It sees the CPU on its local Pods spiking and begins its reactive scaling process, adding new Pods to handle the increased local load. This process is slower, taking a few minutes, but it doesn't need to be instant anymore. The global re-routing has already bought it the precious time it needs to expand the "beach." Once the local cluster has stabilized with more Pods, the global network can then ease off the re-routing and send the full US traffic load back to the newly reinforced Ohio region.

This multi-layered system - combining proactive global distribution with reactive local scaling - was our masterpiece. It allowed us to absorb the most extreme, unpredictable traffic spikes imaginable, not just surviving them, but doing so without our on-call engineers even receiving a single alert. It was the ultimate validation of our long and complex journey to the edge.

## Chapter 16: Key Takeaways

- **To serve dynamic pages in tens of milliseconds you need compute and the data it reads in the same building as the user. A CDN moves only the packet; an edge network moves the kitchen.**
- **Read local, write global. Shoppers read a thousand times per purchase; serve the reads from the nearest region and let the rare write pay the round trip to the single primary.**
- **The regional database is not a replica of the primary. It is a consumer-written materialised view of the catalog tables only, with one writer (the Kafka consumer), no conflicts, and rebuildable from the compacted topic.**
- **Do not point nine streaming replicas at one primary across oceans: each slot forces the primary to retain WAL for the slowest replica. A durable log decouples them; a slow region cannot hurt Mumbai.**
- **Anycast turns one IP into "the nearest healthy region" using the internet's own routing, before a connection even opens. It is the front door that makes a multi-region system look like one server.**
- **Fault isolation is a property of independence. A region that needs nothing from the others survives their outage; a region that calls home on every request does not.**
- **A network sized for latency is over-provisioned for load by construction. That headroom, not the autoscaler, is what absorbs a flash crowd.**
- **One cloud region per country is not an edge. India needed seven points of presence; the cloud offered one, which is why the next chapters leave the cloud's network and eventually the cloud.**

## Chapter 17: One Address, Nine Places: Owning Our Front Door

### 3:15 AM, Again

The clock said **3:15 AM**. This time, nobody was calling me.

The office was dark except for my screen. The company was asleep, the servers were healthy, and the only sound was the fan of my laptop. I had been staring at the same email draft for twenty minutes. It was three lines long.

> 1.  AS16509
> 2.  103.181.194.0/24
> 3.  /24

That was the whole message. No greeting, no explanation. Three lines to a government help desk in Delhi, asking them to record, in the internet's official registry, that Amazon was allowed to announce a block of 256 IP addresses that belonged to us.

I hit Send at 3:15 AM on the 16th of February, 2022, and I remember the feeling exactly. It was not relief. It was the feeling of pushing a boat off a shore and not knowing where the current went.

I thought the hard part was behind me. I thought the engineering was the hard part. I was about to learn that the hardest problem in building a global network is not routing packets. It is getting three organizations who have never spoken to each other to agree on a form.

To understand why I was awake at 3 AM sending three lines to a help desk, you have to go back a few months, to a whiteboard and a principle I refused to give up.

### Nine Doors, One Business Card

The edge network plan was on the whiteboard: nine regions, nine Kubernetes clusters, nine database replicas, one global brain. The team was excited. Then one of our senior engineers asked the question that stalled the whole room.

"How does a customer's browser know which of the nine to go to?"

It sounds like a small question. It is the entire problem.

Every seller's store needed one address, something they could print on a business card and share on WhatsApp. But the thing behind that address was now in nine places. We needed a way for a single name to lead each visitor to the nearest door, automatically, without the visitor or the seller doing anything.

I had one rule going into this, a rule that shaped every decision in the chapter: **I wanted a vendor-free platform.** Whatever we built, I did not want our sellers' domains, our addresses, or our front door to belong to AWS or anyone else. If we ever wanted to leave, nothing a customer had configured should ever have to change. That rule ruled out the easy answers one by one.

#### Option 1: Nine Load Balancers, Nine IP Addresses

The obvious approach: put a load balancer in each of the nine regions, each with its own IP address, and ask sellers to add all nine to their domain's DNS.

It fails in three ways.

- **DNS has no sense of geography.** When a domain has nine addresses, a browser picks one essentially at random. A shopper in Delhi was as likely to be sent to our Ohio cluster as to Mumbai. We would have built a global network and then routed people around the world at random.
- **Failover is slow.** If one region died, its IP would still be in DNS for as long as every resolver on the internet cached it, which can be hours. For that whole time, one in nine visitors would hit a dead address.
- **It asks a kirana store owner to manage nine DNS records.** We had built an entire company on the idea that a seller should never have to do anything like that.

#### Option 2: The CNAME, Like Every SaaS

Every software company with custom domains does this. You tell the customer: point `crm.yourcompany.com` at `customers.oursaas.com` with a CNAME record. They map a name to our name, and we handle everything behind it. We can change IPs, move regions, do whatever we want, and their record never changes.

It is clean, and it is vendor-free, and it was useless to us for one reason.

**A CNAME cannot live on a root domain.** The DNS specification, written in the 1980s, forbids a CNAME on the "apex" of a domain, where the records that make the domain exist at all must live. `shop.priyasjewels.com` can have a CNAME. `priyasjewels.com` cannot. A few modern DNS providers offer workarounds, but most of our sellers were on registrars that had never heard of them.

And our sellers did not want `shop.priyasjewels.com`. They were small businesses with one domain, and that domain was their brand. **Most of our stores were root domains.** The standard answer, the one every SaaS in the world used, did not fit the people we were building for.

So we were stuck. We needed one IP address, not a name, that a seller could put in a plain A record, and that single IP address had to somehow lead to the nearest of nine data centers.

#### How Does a CDN Do It?

When you are stuck, look at who has already solved your problem at a bigger scale. I started pulling apart how CDNs worked. Cloudflare serves a large fraction of the internet from a handful of IP addresses. Google's public DNS resolver is 8.8.8.8, one address, and it answers in a few milliseconds from anywhere on Earth. These are not nine addresses behind a clever DNS trick. They are **one address, in hundreds of places at once.**

The moment I understood how they did it, the whiteboard problem dissolved. The answer was Anycast, and it was not a product you buy. It was a property of how the internet itself routes traffic.

### The Internet's Postal Service

#### BGP, the Protocol That Runs Everything

The internet is not one network. It is roughly a hundred thousand independent networks, called **Autonomous Systems**, each identified by a number, an **ASN**. Your mobile carrier is one. Amazon is one. A small hosting company in Pune is one. These networks connect to each other, and they need a way to tell each other where things are. That language is **BGP**, the Border Gateway Protocol, and the whole conversation consists of one kind of sentence:

*"I can deliver traffic for these addresses."*

- **Analogy:** Think of every network as a country's postal service. Each one announces to its neighbors which postcodes it delivers to. The neighbors pass that announcement along, adding themselves to the path. Within a few seconds, every post office on Earth knows a route to every postcode, and when a letter arrives, each one forwards it along the shortest path it has heard, measured in how many postal services the letter must pass through.

Normally, one postcode is announced by exactly one country. **Anycast is the decision to break that rule on purpose.**

You take one block of addresses and announce it from nine places at once. No post office finds this strange. Each one simply hears nine paths to the same postcode, picks the shortest, and sends the letter that way. A router in Germany sees a short path to Frankfurt and a long one to Mumbai, so Frankfurt wins. A router in Chennai sees the opposite. Nobody coordinates anything. The internet's own shortest-path logic does the routing for you, for free, forever.

![Figure 17.1: Anycast. One /24 prefix is announced over BGP from nine PoPs at once; every router on the internet picks the shortest path it has heard, so a shopper in Chennai lands in Mumbai and a shopper in Germany lands in Frankfurt, with one A record.](figures/fig-17-1.svg)


It solved every part of the whiteboard problem at once:

- **One IP address**, which a seller can put in a plain A record on a root domain.
- **Geography for free**, because "shortest path" on the internet almost always means "physically nearest."
- **Failover in seconds**, because if a region stops announcing, every router simply forgets that path and uses the next shortest. No DNS caches to wait out.

There was one catch, and it was the whole reason I ended up emailing a help desk at 3 AM.

**You cannot announce an address you do not own.** Every address AWS had ever given us belonged to AWS. To announce an address from nine places, and to be able to one day announce it from somewhere other than AWS, the block had to be ours. Registered to Dukaan, in the internet's official records, with our name on it.

### "Are You Aware?"

#### Getting Our Own Addresses

IP addresses are allocated by regional registries. For India, that registry is **IRINN**, the Indian Registry for Internet Names and Numbers, a division of NIXI, the body that also runs the .in domain. If you want a block of IP addresses as an Indian company, IRINN is where you go.

We applied for the smallest block the internet will route: a **/24**, 256 addresses. Anything smaller and the routers of the world simply refuse to carry it. There was paperwork, there was justification, and eventually there was a block of addresses with "GROWTHPOND TECHNOLOGY PVT LTD" next to it in the registry. For the first time, a piece of the internet belonged to us.

Owning the addresses was step one. Step two was authorizing someone to announce them, and that is where the three weeks began.

#### The ROA, or Why Anyone Should Believe You

If any network could announce any addresses, the internet would collapse within an hour. Someone would announce Google's addresses and swallow its traffic. This has actually happened, more than once, by accident and otherwise.

The defense is a system called **RPKI**, and its core record is the **ROA**, the Route Origin Authorization. A ROA is a signed statement, filed with your registry, that says: *"The owner of this address block authorizes this ASN to announce it."* Routers around the world check the ROA. An announcement without one is treated as suspicious and often dropped.

So to have AWS announce our block, we needed a ROA on file at IRINN naming Amazon's ASN, **AS16509**. That was the three-line email. In most of the world, this is a two-minute task. APNIC, the registry for the wider Asia-Pacific, has a web portal: log in, fill in the ASN and prefix, click create. ARIN in America has one. RIPE in Europe has one.

IRINN did not have one. Everything was an email to the hostmaster, handled as a ticket, by people who had, as far as I could tell, never processed this particular request before.

#### The Three Weeks

For two weeks after my 3 AM email, nothing happened. I chased it. Meanwhile, a second requirement surfaced. AWS's process for bringing your own IP requires you to prove you control the block by placing a certificate, a long blob of text, in the public **remarks** field of your address record. Another ticket, another email. The registry asked me to resubmit the entire record in their exact format, every field, every line. I did. Then Amazon's own team pointed out that what I had pasted was the public key, not the certificate. Another email.

Then came the message that stopped me cold. The registry had written directly to **Amazon**, to their abuse and network operations addresses, and copied me:

> "@Amazon.com, Inc.: The request has been received for the creation of ROA with AS16509. Are you aware?"

They wanted Amazon's **consent**.

I understood why. In the registry's world, a ROA names an ASN, and the ASN's owner should agree to it. For an ISP authorizing its own upstream, that makes perfect sense. But Amazon's ASN is announced on behalf of thousands of customers. Amazon does not give consent. It does not even have a person to ask. Its public documentation says, in effect, *create the ROA with our ASN and we will take it from there.* The one organization the registry wanted a yes from had a written policy of never saying yes to anyone.

I was now the translator between a national registry in Delhi and the largest cloud provider on Earth, two organizations that had never spoken and had no reason to start.

I pulled our AWS account team into the thread. I attached a screenshot of a support ticket where Amazon confirmed the ASN was public and no consent was needed. The registry replied: *"Reply should come from registered email id."* It had to come from Amazon, from an address in the registry's own records.

In the end, Amazon's account manager wrote into the thread himself. The message was polite and firm: Amazon does not provide a network operations contact for this process, the procedure is public documentation, the customer may ask their registry to create the ROA. The registry accepted it. The ticket was marked resolved on the afternoon of the 7th of March.

Twenty days, start to finish. Three tickets. Two companies that would not talk to each other. One three-line request.

#### Teaching AWS to Announce It

With the ROA in place, the AWS side could begin, and it had its own version of the same problem. The feature is called **BYOIP**, "Bring Your Own IP." You prove you own a block, and AWS announces it from their network. Combined with **AWS Global Accelerator**, which runs Anycast across AWS's own global edge and forwards each visitor to the nearest healthy endpoint, it was exactly the architecture on the whiteboard: one address, our address, announced everywhere, leading to the load balancer in front of each regional cluster.

The problem was that almost nobody in India had done it.

BYOIP is not something you click through. It involved **six calls with AWS's network teams**, people in time zones far from ours, walking through a process that their own front-line support had never seen. At one point they brought an older customer of theirs onto a call, someone who had been through it before, to cross-reference what we were doing against what had worked for them. We were, as far as anyone could tell, one of a handful of AWS customers in the country who had ever tried to bring their own addresses into the cloud.

And then, one day, it worked. Our block, registered to our company in Delhi, was being announced from AWS's edge locations. A seller in Pune added one A record to one IP address, and a shopper in Frankfurt reached Frankfurt while a shopper in Chennai reached Mumbai. Global Accelerator handled the health checks and the failover. The front door was open, and for the first time, the address on it was ours.

![Figure 17.2: A region fails. Mumbai stops announcing, its BGP route is withdrawn, and within seconds every router forgets that path and sends the Chennai shopper to the next shortest PoP, Singapore, at about 60 ms instead of 20.](figures/fig-17-2.svg)


### Vendor-Free on Paper

I want to be honest about what we had and had not achieved.

The addresses were ours. The ROA was ours. If a seller pointed a domain at us, that configuration would survive anything we did to our infrastructure, forever. That was the principle, and we had kept it.

But the **announcing** was still Amazon's. We did not run a single router. AWS decided how traffic was steered, on the knobs they offered, at the price they set, and that price scaled with every request that passed through the accelerator. Global Accelerator was a good service and it did what it promised. But it was one more piece of the golden cage, and we knew it. Vendor-free on paper is not the same as vendor-free in practice.

The payoff for owning the block came a year and a half later, and it came fast.

In August 2023, when we began moving the edge off AWS onto our own servers at providers like Vultr, we needed new ROAs, this time naming Vultr's ASN. Same registry, same email, same "Are you aware?" sent to the ASN's owner. This time the owner was a hosting company with a network engineer who answered. He confirmed from his work address. The registry rejected it, because their records listed a different domain for the company. He confirmed again from the right one. **Five days**, start to finish, against twenty the first time.

And through all of it, not one seller changed a single DNS record. Their A records pointed at the same address they always had. The address simply started being announced from new places. That is what owning your front door buys you, and how we walked through it, region by region, without a second of downtime, is the story of Chapter 20.

## Chapter 17: Key Takeaways

- **The hard question of a multi-region system is not "where are the servers?" but "how does one address find the nearest one?"** Answer it before you build the regions.
- **DNS round-robin and CNAMEs both fail for root-domain customers.** DNS has no geography and slow failover; CNAMEs cannot live on an apex domain. If your users own their brand's root domain, you need a single IP that lives everywhere.
- **Anycast is not a product. It is BGP used on purpose.** Announce one block from many places and the internet's own shortest-path routing delivers geography and failover for free.
- **You cannot announce addresses you do not own.** Owning your block is the single decision that makes you portable across providers.
- **A ROA is the internet's permission slip.** No one will carry your announcement without one, and getting one depends on your registry's process, which may be a web form or may be three weeks of email.
- **Owning the address is not the same as owning the announcement.** The second half of vendor independence is running your own routing, and that comes later.

## Chapter 18: The Passport Office at the Border: Custom Domains and SSL on the Fly

The edge network had made our stores fast everywhere on Earth. But speed was not the only thing our sellers wanted. As they grew, they wanted something that had nothing to do with milliseconds and everything to do with pride.

They wanted their own name on the door.

### "Why Does My Shop Say Dukaan?"

The request came, as the important ones always did, through Suumit.

"Subhash, every serious seller is asking the same thing," he said. "They love the store. They love the speed. But their link says mydukaan.io. They want priyasjewels.com. They want their own brand, not ours. Shopify gives them this. If we don't, the big sellers will leave."

He was right, and I knew it. A link like mydukaan.io/priyasjewels is fine for a kirana store sharing it on WhatsApp. But a seller who has spent years building a brand, who prints her name on packaging and business cards, does not want to send customers to someone else's domain. A custom domain is a signal: *this is a real business.*

Technically, pointing a domain at a website is an old, solved problem. The hard part was the little padlock.

Every store on the internet today must be served over **HTTPS**. Browsers show a frightening red warning for anything else, and no customer will type their address or pay on a site that their browser calls "Not Secure." HTTPS requires an **SSL certificate** (technically a TLS certificate, but everyone still says SSL), and a certificate is issued for a specific domain name. Our certificate for mydukaan.io was useless for priyasjewels.com. Every single custom domain would need its own certificate.

So how do you give a certificate to a seller?

- **Option 1: Ask the seller to buy one.** This is what the old web did. You go to a vendor, pay a few thousand rupees a year, prove you own the domain, download some files, and upload them to your host. Then you do it all again when it expires. Our sellers were shopkeepers, not system administrators. Asking them to do this was the same as saying no.
- **Option 2: Issue the certificates ourselves, in advance.** Also impossible. We did not know what domain a seller would type until the moment she typed it. And at our scale, "in advance" meant hundreds of thousands of certificates we might never use.

Neither option was acceptable. Suumit put the requirement in one sentence, the way he always did:

"Type your domain. Change one record. Your shop is live, with the padlock. We do everything else."

One record. That constraint turned out to shape the entire design.

### What Happens When a Browser Says Hello

To understand how we solved this, you need to understand the first few milliseconds of a secure connection.

#### The Handshake and the Magic Word

When your browser opens an HTTPS site, it does not just start sending encrypted data. First, it performs a **TLS handshake**, a short negotiation with the server about how they will talk securely. The very first message in that negotiation is called the **ClientHello**.

For years, this created a chicken-and-egg problem for shared servers. One server, one IP address, might host hundreds of websites. But the server had to present a certificate before it knew which website the browser wanted, because the request itself (the part with the domain name in it) was still encrypted. The server was being asked to show a passport before anyone said whose passport they wanted to see.

The fix was a small extension to the handshake with an ugly name: **SNI**, or **Server Name Indication**. With SNI, the browser includes the hostname it wants, in plain text, inside the ClientHello. Before any encryption begins, the server already knows: *this visitor wants priyasjewels.com.*

That one field is the hinge that the entire system swings on. The moment our edge server saw the hostname, it could decide which certificate to present. And if it could decide, it could also decide to go and *get* one.

#### The Passport Office at the Border

Think of each of our nine edge locations as a border post. Every HTTPS request is a traveller arriving at the gate and announcing their name (SNI). The border officer's job is to produce a valid passport (certificate) for that name before letting them through.

- First, he checks the drawer at his own desk. If the passport is there, the traveller is through instantly. This is the **edge cache**.
- If it is not in his drawer, he calls the **national archive**, where every passport ever issued is filed. A few milliseconds later, he has it. He makes a copy for his drawer so he never has to call again. This is our **central certificate store**.
- If the archive has never heard of this traveller, the officer does something that sounds impossible: he applies to the **passport office** on the spot, gets a brand-new passport issued while the traveller waits a few seconds, files it in the national archive, puts a copy in his drawer, and waves the traveller through.

The traveller waits once, for a few seconds, on the very first visit in history. Every traveller after that, at every border post in the world, is through in an instant.

![Figure 18.1: A certificate issued on the fly. On the first visit ever the edge sees the hostname in the ClientHello, misses in the S3 certificate store, completes an ACME order with Let's Encrypt (the challenge may land on any edge and is answered from the store) and files the certificate; every later visit is served from the store and memory.](figures/fig-18-1.svg)


That is exactly what we built.

### Building the Border Post

#### Why We Wrote It in Go

The border post was a small, dedicated service that sat at the very front of every edge location, terminating TLS for every custom domain before handing the request to our storefront service behind it. We wrote it in **Go**.

Go was the obvious choice for three reasons:

- **The hook was already there.** Go's standard library TLS implementation lets you supply a function that is called during every handshake with a simple question: *"Here is the hostname the client asked for. Which certificate should I use?"* That one callback is the border officer. We did not have to fight the language to get it; it was built in.
- **Concurrency is cheap.** A busy edge handles thousands of handshakes per second. Go's lightweight goroutines made this trivial, where the same workload in Python would have fallen over.
- **It ships as one binary.** No runtime, no dependencies, no "it works on my machine." We built one static binary and ran the identical file in all nine regions.

#### The Three-Tier Lookup

Every handshake triggered the same lookup, from fastest to slowest:

- **Tier 1: Memory.** Hot certificates lived in the service's memory at each edge. A lookup here cost microseconds. For a popular store, this is where virtually every request was answered.
- **Tier 2: Object storage.** Our source of truth for every certificate was a bucket in **Amazon S3**. We chose object storage over our Postgres database deliberately: certificates are opaque blobs, every region needs to read them, they change rarely, and S3 is cheap, durable, and replicated without any work from us. A cache miss at the edge meant one fetch from S3, a few milliseconds, and then the certificate was in memory for good.
- **Tier 3: Issue a new one.** If S3 had never heard of the domain, the service requested a brand-new certificate from a Certificate Authority, right there, while the visitor's browser waited.

The Certificate Authority was **Let's Encrypt**, the free, automated CA that changed the economics of the web. It issues certificates through a protocol called **ACME**, which exists precisely so that software, not humans, can request certificates. Instead of forms and payments, the CA asks a single question: *prove you control this domain.*

#### The Guard at the Gate

Before our service asked Let's Encrypt for anything, it performed a check that every system like this must have.

Anyone on the internet can point a domain at any IP address. If a stranger pointed randomdomain.com at our Anycast IP and we blindly issued a certificate for it, two bad things would happen. We would be issuing certificates for domains that have nothing to do with us, and we would burn through Let's Encrypt's rate limits on behalf of people who were not even our sellers. A hostile actor could use this to lock us out of issuing certificates for our real customers.

So the service held a hard rule: **never request a certificate for a hostname that is not registered to a store in our database.** The seller had to add the domain in her dashboard first, and the domain had to resolve to us. Only then would the border officer apply for a passport. Otherwise, the connection was simply refused.

### One Record, and the Trouble It Caused

Suumit's requirement of "change one record" sounded like a product detail. It turned out to be the source of our two hardest engineering problems in this project.

#### Why Not Just Use a CNAME?

The standard way to point a domain at a platform is a **CNAME** record, an alias that says "shop.priyasjewels.com is really just another name for stores.mydukaan.io." But, as Chapter 17 explained, a CNAME cannot live on the apex of a domain, and our sellers wanted priyasjewels.com, not shop.priyasjewels.com.

For a naked domain, the only universally supported option is an **A record**: a plain IP address. Which meant we had to give every seller a single, fixed IP address that would work for every visitor anywhere in the world, forever.

We had exactly one of those. Our **Anycast IP**.

This is where the edge network and the custom domain feature became inseparable. Without Anycast, "one record" would have meant choosing one data center for every seller's domain, and a shopper in Frankfurt visiting an Indian seller's site would have been routed to Mumbai. With Anycast, the seller typed one IP address once, and the internet's own routing delivered each visitor to the nearest border post. The A record pointed at a number that lived everywhere at once.

For stores on our own subdomains (priyasjewels.mydukaan.io), we did not need any of this. We controlled the DNS for mydukaan.io ourselves, so we proved ownership to Let's Encrypt with a DNS record and received a single **wildcard certificate** covering every subdomain. Millions of stores, one certificate. The custom domain problem was hard precisely because we did *not* control the seller's DNS.

#### The Validation Request That Could Arrive Anywhere

Now for the part that genuinely twisted our brains.

Because we did not control the seller's DNS, we proved ownership of custom domains using ACME's **HTTP challenge**. It works like this. When our service asks for a certificate for priyasjewels.com, Let's Encrypt replies with a random **token** and says: *put this token at a specific URL on that domain, and I will come and fetch it. If I find it, you control the domain.*

On a single server, this is trivial. You get the token, you serve it, the CA fetches it, done.

On an Anycast network, it is anything but. Consider the sequence:

- A shopper in Mumbai visits priyasjewels.com for the first time.
- Our **Mumbai** edge receives the handshake, finds no certificate, and starts the issuance. It receives the token from Let's Encrypt.
- Let's Encrypt's validation servers, which live in **data centers in the United States and Europe**, now make an HTTP request to priyasjewels.com to fetch the token.
- That request resolves to our Anycast IP. The internet routes it to the nearest edge to the *validator*, not to the edge that started the process. The validation request lands in **Ohio**, or **Frankfurt**.
- Ohio has never heard of this token. It was handed to Mumbai.

The validation fails. Not because anything is wrong with the domain, but because our own network, doing exactly what we designed it to do, routed the examiner to a different border post than the one filling out the application.

It gets worse. Let's Encrypt deliberately validates from **multiple vantage points around the world** at the same time, to prevent attackers from fooling a single validator. So the token request does not arrive at one wrong edge. It arrives at several, simultaneously.

The solution, once we saw it, was simple. The token could not live in the memory of the edge that requested it. It had to live somewhere every edge could see.

So the challenge tokens went into **S3 as well**. When Mumbai received a token, it wrote it to the central store before telling Let's Encrypt to proceed. And every edge, in every region, followed one rule: *if a request arrives for the ACME challenge path, do not look in memory. Look in S3.* Ohio received the validator's request, fetched the token from the central store, and served it. Frankfurt did the same. Validation passed. Mumbai received the certificate, wrote it to S3, cached it, and completed a handshake that had started a few seconds earlier for a shopper who had no idea any of this was happening.

This is the beautiful, slightly terrifying nature of distributed systems. A feature that makes your network global also makes the simplest handshake in the world a coordination problem between data centers on three continents.

#### Renewals and the Stampede

Let's Encrypt certificates are valid for only **90 days**. This is a feature, not a limitation; short lifetimes limit the damage of a stolen key. But it means that at our scale, certificates were expiring every single day, and a human could never be involved.

A background worker scanned the central store continuously and renewed any certificate that was within 30 days of expiry, long before anyone would notice. The new certificate was written to S3, and the edges picked it up, because every edge treated a cached certificate approaching expiry as stale and re-checked the central store before serving it.

Then there was the stampede, the same disease Chapter 7 diagnosed in the Redis cache: nine edges discovering at the same moment that a popular store needs a new certificate and all nine applying to Let's Encrypt for the same name, where the duplicate-certificate limit means the sixth would fail, and so would every request after it for a week. The cure was the Chapter 7 **lock**: an edge claimed the hostname in the central store before issuing, the winner did the work, and the other eight waited and then found the fresh certificate already in S3. One passport office visit, nine border posts served.

### The Sunday Gavran Misal Went Dark

For months, the system ran so quietly that we almost forgot it existed. Then gavranmisal.com reminded us.

You have met this seller before. The Pune eatery whose 114 database queries taught us about caching in Chapter 7, and whose 2,000-product catalog exposed Rohan's sorting bug in Chapter 6. They were one of our oldest and most beloved customers, and by now they were running on their own domain.

On a Sunday evening, right at the dinner rush, the owner called Suumit in a panic. Customers were telling him his website had been **hacked**. Every one of them was seeing a full-screen red warning: *"Your connection is not private."* Nobody would order. He was losing his busiest hour of the week.

Nothing had been hacked. The certificate had **expired**.

We dug in. The renewal worker had been trying to renew gavranmisal.com for weeks, and failing every time. The failures were sitting in a log that nobody was alerted on. The certificate had marched, day by day, toward its expiry date while the system dutifully recorded its own failure to prevent it.

Why was the renewal failing? The seller had recently put his domain behind a third-party service that sat between the internet and us, and it was intercepting the very path Let's Encrypt used to fetch our challenge token. The validator never reached our edge. From Let's Encrypt's point of view, we could no longer prove we controlled the domain. From our point of view, a renewal had silently failed, and nothing screamed about it.

We fixed the immediate problem within the hour: had the seller remove the interception for that path, forced a renewal, and the padlock returned. But the real lesson was not about that one setting.

The lesson was that **a renewal that fails silently is a certificate that will expire loudly.** A certificate system is not done when it can issue certificates. It is done when it can tell you, weeks in advance, exactly which certificates it is failing to renew and why. We added alerting on every failed renewal, a dashboard of certificates by days-to-expiry, and a proactive message to sellers whose DNS or proxy settings would block renewal. Gavran Misal never went dark again.

### The Padlock Nobody Notices

The feature shipped quietly. There was no launch, no announcement. A seller typed her domain into a text box, changed one A record at her registrar, and a few minutes later her shop was live at her own name, with the padlock, in every country on Earth. The first visitor waited a couple of seconds. Nobody after that ever waited at all.

Sellers never saw the Go service, the S3 bucket, the tokens criss-crossing the Atlantic, or the lock that stopped nine data centers from stampeding a passport office. They saw their name on the door. That was the point.

## Chapter 18: Key Takeaways

- **SNI is the hinge.** The browser announces the hostname before encryption begins, which means a server can choose, and even issue, a certificate per request.
- **"One record" is a product requirement with deep technical consequences.** Naked domains cannot use CNAMEs, so a custom domain feature at global scale needs a single fixed IP that lives everywhere. That is Anycast.
- **Cache in layers.** Memory at the edge for speed, object storage as the single source of truth, and the Certificate Authority only as a last resort.
- **Never issue a certificate for a hostname you cannot tie to a tenant.** The guard protects both your rate limits and your reputation.
- **On an Anycast network, any edge may answer.** Validation tokens, locks, and anything else a Certificate Authority might ask about must live in shared storage, never in one server's memory.
- **Automate renewals, then alert on their failures.** A renewal that fails silently is an outage scheduled for a date you have not checked.

## Chapter 19: The Whale: Onboarding an Enterprise Juggernaut

Our public performance tests and the story of the Shark Tank effect started making waves in the Indian D2C community. Our message was clear and backed by data: Dukaan was faster than Shopify. This bold claim acted like a magnet, attracting not just the small sellers we had started with, but also much bigger fish.

One day, Suumit got a call that made us all stop in our tracks. It was from the leadership team at **Wow Skin Science**, one of the largest and most successful D2C brands in India. They were a 1000-crore-a-year behemoth. They had seen our claims, and they were intrigued, but deeply skeptical. Their challenge was simple: "Prove it."

This was the beginning of a new chapter, one that would force us to move beyond a one-size-fits-all platform and build a true enterprise-grade solution.

### The Challenge and the "Oh Shit" Moment

The team at Wow Skin Science was sharp. They agreed to a one-week trial. They wouldn't move their whole store, but they would run a small, targeted campaign to a landing page hosted on Dukaan. They wanted to see our edge network in action with their own real-world traffic.

For that week, our entire team was on high alert. We watched the dashboards as their campaign traffic came in. And our platform performed flawlessly. The pages loaded in the blink of an eye, the user experience was fluid, and our performance claims were validated with their own data. They were impressed.

A week later, they called back.

"We're convinced," their Head of Technology said. "The performance is incredible. We want to migrate our entire operation - our full catalog, our millions of customers, our entire 1000 crore/year business - to Dukaan."

The initial reaction in our team Slack was pure euphoria. This was the ultimate validation of everything we had built. Landing a client of this magnitude would change the trajectory of our company overnight.

Then, the euphoria was replaced by a quiet, collective "Oh, shit..." moment of terror.

The scale of Wow Skin Science was unlike anything we had ever handled. Their order volume was projected to be **20 times greater** than the current total volume of all our other 5 million stores combined. A single one of their new product launches would generate more traffic than the Jain Shikanji Shark Tank spike.

We were staring at a whale, and we had to figure out how to get it into our boat without sinking the entire fleet.

#### The Noisy Neighbour

Our global edge network was designed to handle massive *read* traffic. But the *write* traffic - the new orders, the customer signups, the inventory updates - all eventually had to be processed by our single, central master PostgreSQL database in Mumbai.

Until now, this was fine. Our millions of small sellers created a predictable, distributed load. But Wow Skin Science was different. They were a single entity that could generate an apocalyptic amount of write traffic in a very short period of time.

This created the classic **"noisy neighbor" problem**.

- **Analogy:** We had built a massive, efficient public highway system (our platform). Now, a convoy of a thousand giant monster trucks (Wow Skin Science) wanted to use our highway. If they all hit the road during a flash sale, they could create a traffic jam so immense that it would bring all the normal cars (our millions of small sellers) to a complete standstill.

Conversely, a viral moment from one of our millions of smaller stores could, in theory, cause a tiny slowdown that would impact Wow's critical operations. For a brand of their size, this shared risk was a non-starter. We couldn't put the whale in the same fish tank as everyone else. We had to build them their own, private ocean. This led us to our first real implementation of **database sharding**.

### The Enterprise Fortress

The architectural solution was clear: we had to isolate them completely. We couldn't just give them more powerful servers; we had to give them their own, dedicated infrastructure, starting with the database.

#### What Sharding Is

We had already scaled our database *reads* using replicas. But sharding is a technique for scaling database **writes**.

- **Analogy:** Our current database is a single, giant central library for the entire country. It's getting too busy to handle both public requests and the massive, specialized requests from a giant corporation. **Sharding** is the decision to build a completely separate, new national library dedicated exclusively to "Corporate and Enterprise" clients, while the original library continues to serve the general public. They are two independent systems with their own staff and resources.

In technical terms, sharding is a type of horizontal partitioning. Instead of just having one master database, you have multiple master databases, and a routing layer in your application decides which database to talk to for any given request.

#### A Shard per Enterprise

We designed a simple but incredibly powerful sharding strategy.

- **The Public Shard:** This was our existing, powerful master database cluster. It would continue to serve our millions of existing and future small and medium-sized sellers.
- **The Enterprise Shard:** We provisioned a brand new, completely separate master database cluster with its own dedicated, top-of-the-line bare-metal hardware. This shard was created for one purpose and one purpose only: to serve Wow Skin Science.

This required a significant change in our application's core logic. We had to build a "shard router" into our code. Before our application executed any database query, it would first perform a simple check:

- What store_id is this request for?
- Is this store_id on our list of enterprise clients?
- If **yes**, open a connection to the **Enterprise Shard DB**.
- If **no**, open a connection to the **Public Shard DB**.

This logic was implemented across our entire codebase, ensuring that the data and the workload for our enterprise clients and our public sellers would be completely isolated from each other, from the moment the request first hit our application.

#### What Sharding Actually Breaks

The four-line router above is the easy part. Everything that silently assumed "there is one database" is the hard part, and we found each assumption by breaking it.

- **Auto-increment IDs collide.** Two primaries each handing out `order_id = 1, 2, 3...` means two different orders called 4,017. Every table that could live on more than one shard moved to globally unique identifiers: UUIDs for most things, and for orders, where sellers wanted something short and sortable on an invoice, a Snowflake-style ID with the shard number baked into its bits. Changing a primary key type on a live system is a Chapter 6 expand-and-contract migration of the most delicate kind, and it took longer than the shard itself.
- **The shard map is a dependency on every request.** `store_id → shard` has to be answered before any query can run, which means it has to be fast and it has to be available. We kept it in a small table on the public primary, cached it in Redis with a long TTL, and baked a copy into every deploy as a fallback, because a request that cannot find its shard is a request that cannot do anything.
- **Migrations run everywhere.** A schema change now has to be applied to every shard, in order, with the same expand-and-contract discipline, and the pipeline from Chapter 6 grew a loop. A migration that succeeds on the public shard and fails on the enterprise shard leaves two databases with different schemas and one codebase, which is an outage waiting for the next deploy.
- **Cross-shard queries stop existing.** "How many orders did the platform take today?" was one `SELECT`. Now it is one per shard plus an addition, and anything with a `JOIN` across tenants on different shards is impossible. All platform-wide analytics moved off the transactional databases entirely, into a warehouse fed by the Kafka topics, where the question "how many orders today" is one query again. This was overdue anyway; Chapter 5 had already moved reports to the replica, and the shard just finished the argument.
- **Every downstream system needs to know.** Debezium ran one connector per shard, both feeding the same Kafka topics, so the edge consumers in Chapter 16 and the search indexer in Chapter 11 never knew a second primary existed. The nightly backups, the lag alerts, the reconciliation jobs: each one became a loop over shards. There is no part of the operational surface that sharding does not touch.

![Figure 19.1: What the shard costs. A router maps store_id to a shard on every request, and everything that assumed one database must be redone per shard: globally unique IDs, migrations, connectors, backups, and analytics moved to a warehouse.](figures/fig-19-2.svg)


#### Onboarding a Whale

The shard was built. The brand still had to get onto it, and moving a thousand-crore business from one platform to another is a project with a checklist, not a button.

1.  **The catalog.** Thousands of SKUs with variants, images and descriptions, exported from the old platform and imported in batches, with the import running on the enterprise shard and never touching the public one.
2.  **Customers.** Millions of them. Here the Chapter 2 decision paid off a third time: Dukaan has no passwords, so there were no password hashes to migrate, no "reset your password" email to millions of people, and no window where half the customers could not log in. A phone number is a phone number on any platform.
3.  **Order history.** Imported read-only, so that a customer who bought in 2021 could still see the order in 2023, and so that the brand's support team kept its memory.
4.  **Redirects.** Years of Google rankings pointed at the old platform's URL structure. Every old product and category URL got a permanent redirect to its new address, generated from the import mapping, because losing the search traffic would have made the fastest store in India the emptiest.
5.  **The domain.** The brand's own domain, with its own certificate, moving onto our Anycast address: the entire machinery of Chapter 18, for the one seller whose domain mattered most.
6.  **The cutover.** A final catalog and order sync, DNS switched with a low TTL, and the old platform left running read-only for a week in case anything had been missed. Nothing was, but the week was not optional.

### The Flash Sale Problem Is Not About Shards

The shard solved the noisy-neighbour problem. It did not solve the problem the brand actually had, and I want to end the chapter there, because it is the one that catches every e-commerce engineer eventually.

A D2C flash sale is not a lot of people buying a lot of things. It is a lot of people buying **the same thing**. A launch drops at 8 PM, and in the first minute twenty thousand people try to buy the same serum, of which there are three thousand units. In the database that is twenty thousand transactions all trying to update **one row**: the stock count for that SKU. A dedicated shard with the best hardware money can buy does not help, because the bottleneck is not the machine. It is the row lock. PostgreSQL takes the lock for the first transaction, the other 19,999 queue behind it, the queue is longer than the request timeout, and the storefront shows errors to people holding their credit cards. Meanwhile, if the code checks stock and then decrements it in two steps, the race between those steps oversells the serum, and the brand ships refunds for a week.

Three changes made the whale's launches boring.

- **One statement, not two.** Never read the stock and then write it. `UPDATE inventory SET stock = stock - 1 WHERE sku_id = ? AND stock > 0` is atomic: it either decrements and returns one row, or touches nothing and returns zero, and the second case is "sold out." No race, no overselling, by construction.
- **Reserve in Redis, settle in Postgres.** Even atomic, twenty thousand updates to one row serialise. So the hot counter moved to Redis, which can decrement a single key a hundred thousand times a second: a small Lua script checked and decremented the reservation count atomically, and only the requests that won a reservation went on to create an order in Postgres. The database saw three thousand writes, not twenty thousand, spread over the seconds it took people to pay, and the other seventeen thousand got "sold out" in two milliseconds without touching it. A reservation that was not paid for within ten minutes was released back. Chapter 7's rule about never caching money was about truth, not throughput; the truth stayed in Postgres, the queue moved to Redis.
- **Queue the write path.** For the largest launches we went one step further: the storefront accepted the order into a Kafka topic and returned "confirmed" to the shopper, and consumers wrote orders into the shard at the rate it could sustain. Twenty thousand people got an instant acknowledgement; the database got a smooth stream instead of a wall. The shopper could not tell the difference, and the primary never saw a spike again.

![Figure 19.2: Three ways to sell 3,000 serums to 20,000 buyers. An atomic UPDATE never oversells but still queues on one row; a Redis Lua reservation lets only 3,000 winners reach Postgres; for the biggest launches orders are queued in Kafka and written serially.](figures/fig-19-1.svg)


The brand's first launch on Dukaan took eleven thousand orders in the first four minutes. The public shard, serving five million other stores, did not record a blip, which was the promise of the fortress. The enterprise shard's CPU barely rose, which was the promise of the three changes above. And the number that mattered to the brand, the number of serums sold that did not exist, was zero.

#### The Benefits of the Fortress

This architecture solved the "noisy neighbor" problem perfectly.

- **Performance Isolation:** A massive flash sale on the Wow Skin Science store would hammer their dedicated enterprise database shard, but our millions of other sellers on the public shard would feel zero impact. Their monster trucks now had their own private superhighway. Conversely, if a product from a small seller went viral, the resulting traffic spike on the public shard would not cause even a millisecond of delay for Wow's operations.
- **Enhanced Security and Control:** For a large enterprise client, this data isolation was a massive feature. Their customer and order data wasn't just logically separated; it was physically separated onto different machines, providing a higher level of security and making it easier to meet compliance standards.
- **A Scalable Model for the Future:** This architecture gave us a repeatable playbook for the future. When the next enterprise whale came along, we wouldn't have to panic about the capacity of our public database. We could simply provision a new, dedicated "Shard 3" for them. This decision was the foundation of our new "Dukaan Enterprise" offering, allowing us to serve two vastly different market segments without compromising the experience of either.

The architecture is built. It has been tested by fire. Now, we enter the final phase of our journey: mastering the powerful, complex, and expensive machine we have created.

## Chapter 19: Key Takeaways

- **One customer at 20× the load of everyone else combined is a noisy-neighbour problem no amount of vertical scaling solves. Isolate them.**
- **Sharding is horizontal partitioning of the primary: multiple independent databases, with a router in the application choosing one by a key (for us, store_id).**
- **Shard by tenant tier, not by hash, when the risk is a few giant tenants. A dedicated enterprise shard gives the whale performance isolation and gives everyone else protection from the whale.**
- **Physical data isolation is a sellable feature. Enterprise buyers pay for the fact that their orders sit on different machines from the public tier.**
- **Build the shard router once and provisioning the next whale is a configuration change, not a project.**
- **Sharding breaks everything that assumed one database: auto-increment IDs (use UUIDs or Snowflake IDs), migrations (loop every shard), cross-tenant queries (move analytics to a Kafka-fed warehouse), and every backup, alert and connector (one per shard).**
- **The shard map is on the path of every request: cache it, and ship a fallback copy with the code.**
- **A flash sale is thousands of writes to one row. Hardware does not fix a row lock. Decrement atomically (UPDATE ... WHERE stock \> 0), move the hot counter to Redis with a Lua reservation, and queue the write path through Kafka for the biggest launches.**
- **Passwordless login is a migration feature: millions of customers moved platforms with no reset emails and no lockout window.**
- **Never cut over a large tenant without redirects for every old URL. The search traffic is worth more than the speed.**

### Interlude: Mastering the Machine

Building a powerful engine is one thing. Learning how to tune it for maximum performance, refuel it efficiently, and automate its maintenance is another. In the chapters that follow, we move from being architects and builders to being master operators.

We had created a global, resilient, and lightning-fast platform. But it was expensive and, at times, still a black box. The next chapters are about our quest for efficiency, visibility, and total automation. It's the story of how we took our powerful machine and turned it into a truly world-class, cost-effective, and self-driving operation.

## Chapter 20: Escaping the Golden Cage: From AWS to Bare Metal

We had done it. We had built our masterpiece on the best foundation we could find: Amazon Web Services. The cloud had given us the power to deploy servers around the world with a few clicks, to build a global database network, and to scale to incredible heights. We were living in a golden age of engineering, powered by the seemingly infinite resources of the cloud.

But we soon discovered that our beautiful home was, in fact, a **golden cage**. It gave us comfort, power, and speed, but it came at a staggering price and kept us locked into a system where we didn't have ultimate control. This is the story of our daring escape.

### The Sixty-Four Lakh Phone Call

The call came at the end of the month. It was Suumit. He wasn't angry or panicked. His voice just had a flat tone of pure, unadulterated shock.

"Subhash," he said, "the AWS bill just came in. It's sixty-four lakh rupees."

I stopped what I was doing. "Sixty-four lakh? For the month?"

"For one month," he confirmed. "Sixty-four lakh. About eighty thousand dollars."

I pulled up our AWS Cost Explorer dashboard. He was right. The graph of our monthly spending wasn't a gentle slope; it was a rocket launch, mirroring the growth of our user base. Our success was literally costing us a fortune, and our profitability was evaporating into the cloud.

I still have one of those statements. It is from a quieter month than the one that prompted the call, and it runs to **133 pages**. The total on the first page reads **₹51,82,118.84**. The remaining 132 pages are the itemized reasons why.

![Figure 20.1: The first page of our AWS statement for July 2022: ₹51,82,118.84 for one month, with 132 more pages of line items behind it.](images/aws-bill-july-2022.png)


We dug into the line items. The culprits were everywhere. We were paying for:

- **Compute, above all.** EC2 instances acting as Kubernetes nodes made up over 60 percent of the bill, spread across **thirteen** AWS regions. Singapore alone was costing us more than Mumbai, our home region.
- **Data transfer.** Nearly seven thousand dollars a month in "digital postage," the fee AWS charges to move bytes between its regions and out to the internet, most of it from the Kafka traffic synchronizing our global network.
- **A load balancer in every region**, twelve of them, each billed by the hour whether busy or idle.
- **A premium for managed Kubernetes (EKS)** in seven regions, before a single node was counted.
- **Support.** More than fifteen hundred dollars a month for the right to open a ticket.
- And, the irony that stung the most: **Global Accelerator**, the service holding up our entire Anycast front door, cost a few hundred dollars. The cheapest line on the bill was the one we actually could not live without.

What was not on the bill was telling too. Our PostgreSQL databases were already running on our own EC2 instances rather than on Amazon's managed database service, so we were already doing the hard work of operating them ourselves. We were paying cloud prices for machines we were managing by hand anyway.

At every layer of our stack, we were paying a "convenience tax." We were paying AWS for the privilege of not having to manage the underlying hardware. In the early days, this tax was worth it. It allowed us to move incredibly fast. But now, that convenience was threatening to bankrupt us. We were trapped in the golden cage.

#### The Economics of Infrastructure

That sixty-four lakh rupee bill forced us to have a long, hard conversation about the fundamental economics of our infrastructure. We had to analyze the trade-offs between the two primary ways of running an internet company: in the Cloud or on Bare Metal.

**Concept: The Cloud vs. Bare Metal Trade-off**

**1. The Public Cloud (AWS, Google Cloud, Azure)**

- **Analogy:** This is like renting a high-end, fully-furnished, and serviced apartment in the heart of a major city.
- **Pros (The "Golden"):**
  - **Speed & Convenience:** You can move in today. The electricity, plumbing, and security are all handled for you. Need another room? Just make a phone call (an API call). This is what allowed us to build our global network in weeks instead of years.
  - **Elasticity:** You can scale up or down on demand. You pay for what you use on a monthly basis.
- **Cons (The "Cage"):**
  - **Prohibitively Expensive at Scale:** You are paying a massive premium for that convenience. The rent is exorbitant because it includes the landlord's staff, their brand, their marketing, and their profit margins on top of the raw cost of the building.
  - **Lack of Control:** You can't change the plumbing or knock down a wall. You are limited by the landlord's rules and the specific "appliance models" (server types) they offer. You are fundamentally renting, not owning.

**2. Bare Metal (Self-Hosted)**

- **Analogy:** This is buying a plot of land and building your own house from the ground up, using a provider like Vultr, Hivelocity, OVH, or a local data center.
- **Pros:**
  - **Drastic Cost Savings:** This is the headline feature. You are only paying for the raw materials: the servers themselves, the power, and the network connection. There is no middleman's profit margin. The cost can be **10x to 20x cheaper** than the equivalent resources in the cloud. That sixty-four lakh rupee AWS bill could become a few lakh.
  - **Total Control & Performance:** You own the house. You can build it however you want. You can choose specialized, high-performance hardware (e.g., servers with the fastest possible CPUs and NVMe drives) that are often better and cheaper than what the cloud providers offer.
- **Cons:**
  - **High Operational Overhead:** This is the massive trade-off. You are now responsible for everything. You have to be the architect, the construction worker, the plumber, and the security guard. If a hard drive fails at 3 AM, there's no AWS support team to fix it; you have to have your own team and processes in place to handle it.
  - **Inelasticity:** You are buying, not renting. It's a capital expense. Scaling up means physically ordering and racking new servers, which can take days or weeks. Scaling down is even harder.

In the beginning, renting the fancy AWS apartment was absolutely the right decision. It gave us the speed we needed to find product-market fit and build our global network. But now our architecture was stable, our workload was predictable, and the rent was simply too high.

We made the bold, terrifying decision to move out. It was time to buy our own land and build our own houses across the globe. It was time to migrate Dukaan to bare metal.

### The Great Migration

The decision was made. We were leaving the golden cage of AWS. But this presented a terrifying new challenge: how do you move your entire global, live production system, serving millions of users, from one provider to another without a single second of downtime?

You can't just turn off the old system and turn on the new one. That would be a planned outage, and in our business, that's unacceptable. We had to perform the ultimate high-wire act: rebuilding our entire infrastructure on a new foundation and seamlessly shifting the traffic over while the show was still in full progress.

#### Our Secret Weapon: The Anycast IP

This entire zero-downtime migration was only possible because of one crucial decision we had made months earlier: **we owned our own IP address space**.

Because our Anycast IP belonged to Dukaan and not to AWS, we had ultimate control over where on the internet it was announced from. We weren't tied to AWS's network. This IP address was our permanent, portable address on the internet. We could move house, but our address would stay the same. This was the key that unlocked our ability to migrate without our users ever knowing.

#### The Strangler Fig on a Global Scale

We decided to apply the same **Strangler Fig Pattern** we used to break apart our monolith, but this time on a global, infrastructural scale.

- **Analogy:** We weren't going to move out of our expensive rented apartment in a single day. Instead, we would start building our new house on the plot of land next door. For a period of time, we would be paying for both the old rent and the new mortgage. We would then gradually start moving our furniture (our traffic), room by room, from the old apartment to the new house. We would test each room thoroughly. Only when the old apartment was completely empty and we were sure the new house was perfect would we finally stop paying rent.

This gradual, controlled migration was the only way to do it safely.

#### The Migration Playbook

**Step 1: Build the New Foundation**

First, we had to build our new houses. We chose two providers for our bare metal: **Vultr**, with data centers spread across the world, and **Hivelocity**, with a strong footprint in the United States. They had powerful servers and prices that made the AWS bill look like a typo, but that was not the main reason we picked them.

The main reason was that both of them would let us do the one thing that made this whole migration possible: **bring our own IP addresses and announce them ourselves.** Both offered a BGP session to the customer, meaning our server could talk directly to their routers and say "I can deliver traffic for Dukaan's addresses." Many bare-metal providers do not offer this at all, or bury it behind an enterprise sales process. At Vultr and Hivelocity it was a support ticket and a form. For a company whose entire strategy was owning its front door, that single feature mattered more than any benchmark.

We rented servers in data centers geographically close to our existing AWS regions, for example in Amsterdam to replace our AWS cluster in Frankfurt, and in New Jersey to replace Ohio.

This is where the "operational overhead" we talked about became very real. We didn't get a nice AWS dashboard. We got a root password to a bare-metal Linux server. We were responsible for everything:

- Installing the operating system.
- Configuring the networking between the servers.
- Building our own Kubernetes clusters from scratch.

We used tools like **k3s**, a lightweight but powerful Kubernetes distribution, to make this process easier. But it was still a massive undertaking. We had to become experts not just in our application, but in the low-level infrastructure it ran on. Over several weeks, we painstakingly built and tested our new, self-hosted Kubernetes clusters in nine new data centers around the world.

**Step 2: Taking the Microphone**

In Chapter 17, we owned our addresses but Amazon did the announcing. Vendor-free on paper. This was the moment we took the microphone ourselves.

By now we had our own **ASN**, our own number in the internet's registry, so that announcements could come from Dukaan rather than from a provider on our behalf. At each new edge, a small server ran **BIRD**, an open-source routing daemon that speaks BGP. BIRD opened a session with the data center's router and made the one announcement that matters: *our prefix, from here.* The data center passed it to its neighbors, and within seconds the new location existed on the internet's map.

![Figure 20.2: One bare-metal region. A rack of k3s nodes behind a top-of-rack switch, and a small server running BIRD that opens a BGP session with the data center's router and announces Dukaan's prefix from Dukaan's own ASN.](figures/fig-20-2.svg)


Two pieces of paperwork had to be in place first, both lessons from the three-week saga in Chapter 17. We filed new **ROAs** with our registry authorizing the new ASNs to originate our prefix. This time it took five days, not twenty. And we made sure the providers' routers were configured to accept our announcement; a BGP session that the other side filters is just a server talking to itself.

For the first time, the decision about where our address lived on the internet was made by a configuration file we controlled, not a cloud console.

**Step 3: The Gradual Traffic Shift**

This was the most critical and delicate phase of the migration. Let's take our European traffic as an example.

- **Initial State:** 100% of our European traffic was being routed via our Anycast IP to our Kubernetes cluster running on AWS in Frankfurt. Our new, self-hosted cluster in Amsterdam was ready, tested, and taking zero traffic.
- **The Dual Announcement:** We started announcing our Anycast prefix from **both** places at once: AWS Frankfurt, still through Amazon's network, and Vultr Amsterdam, through BIRD. For a moment, two front doors in Europe claimed the same address.
- **The Dial:** Here is the honest truth about BGP: it is not a precise instrument. You cannot type "send 1% to Amsterdam." What you can do is make one path look longer than it is, a technique called **AS path prepending**, so that most of the internet prefers the other one. Prepend heavily on the Amsterdam announcement and almost everyone keeps going to Frankfurt; only the networks very close to Amsterdam, for whom it is the shortest path even with the padding, start arriving there. That was our first slice, small and real.
- **Monitor Everything:** We watched our dashboards like hawks. Error rates, page load times, CPU, for that first slice of traffic landing on bare metal. Was the new cluster stable? Was it performing as expected?
- **Ramp Up:** As confidence grew, we shortened the padding on Amsterdam step by step, and more of Europe tipped over to it. Each step was watched before the next. If anything looked wrong, we could pull the Amsterdam announcement entirely, and within seconds every router on the internet would forget it and send everyone back to Frankfurt. The rollback was a one-line change.
- **The Final Switch:** After days of this, we withdrew the Frankfurt announcement. Every European visitor now arrived in Amsterdam, and none of them noticed.

The AWS cluster in Frankfurt was now completely idle, receiving no traffic at all. It was an empty, expensive apartment.

**Step 4: Decommission and Repeat**

With the traffic fully migrated, we could safely log into the AWS console and terminate every single server, database, and load balancer in our Frankfurt region. The first room of the golden cage was dismantled.

We then repeated this incredibly careful and deliberate process, region by region, over the next two months, until our entire global application was running on our own self-hosted, bare-metal infrastructure, announced by our own ASN, from routing daemons we ran ourselves.

### The Bill

When the last AWS region was switched off, Suumit and I looked at the new bills together.

The bare-metal servers, all nine edges across Vultr and Hivelocity combined, came to about **$2,300 a month**. Roughly two lakh rupees, for the infrastructure that had cost sixty-four lakh. A reduction of more than **95 percent**.

![Figure 20.3: The bill before and after. AWS at its peak month (₹64 lakh, about $80,000) and in July 2022 (₹51,82,118.84), the lingering AWS bill for backups and S3, and the nine bare-metal edges at about $2,300 a month: a reduction of more than 95 percent.](figures/fig-20-1.svg)


For a few months, a smaller AWS bill lingered alongside it, around thirteen thousand dollars, almost entirely backup servers and S3 storage. We moved the storage to **Wasabi**, a cheaper object storage provider with no data transfer fees, and that bill faded too.

The servers were faster. We controlled every layer, from the BGP announcement down to the kernel. And not one seller, in two months of moving the entire planet's worth of infrastructure, had changed a single DNS record.

The golden cage was empty, and we had kept the address.

## Chapter 20: Key Takeaways

- **Rent when you need speed and elasticity; own when your workload is stable and the convenience tax exceeds the cost of a team to run it.** The cloud is the right choice until it isn't.
- **Pick bare-metal providers for the features that match your strategy, not just the price.** For us, that was BGP sessions and bring-your-own-IP, which only some providers offer.
- **Owning your addresses is what makes a provider migration invisible to customers.** The address stays the same; only the place it is announced from changes.
- **BGP is a blunt dial, and that is fine.** Use path prepending to shift traffic gradually, watch, and keep the rollback a one-line change.
- **The Strangler Fig Pattern works at the infrastructure level too.** Build the new system alongside the old, move traffic in slices, retire the old only when it is idle.
- **Taking over the announcing is the second half of vendor independence.** Owning the block was the first.

## Chapter 21: The Night Watch: Observability

### 8:30 PM, Five Years Later

The message arrived on a Tuesday evening in June 2025, five years almost to the week after the 3 AM call that opens this book.

> **Suumit:** Urgent **Suumit:** All custom domains are down **Me:** ok **Me:** 2 min

I want to sit with that exchange for a moment, because it embarrassed me more than the 512MB server ever did.

In 2020 we had no monitoring, and the alerting system was Suumit because there was nothing else. By 2025 we had nine regions, our own network, a Kubernetes cluster in every one of them, and a monitoring stack that I had described on two podcasts as sophisticated. We had thousands of metrics, dashboards I was proud of, and an on-call rotation of eight. And the first signal that every seller with a custom domain was dark came from my co-founder, on WhatsApp, with the word "Urgent."

The outage itself was fixed in under half an hour and the cause does not matter for this chapter. What matters is the question I asked the next morning, which is the only question observability is really about: **why did a human know before the machines did?**

The answer was that we had been measuring our system and not our customers. Every service reported its own health: the storefront Pods were up, the certificate service was up, the edges were answering, the databases were fine. All true. And a shopper typing `gavranmisal.com` into a browser got an error, because the path from that shopper to a store page passed through a seam between two healthy services, and nothing we ran was standing where the shopper stood. We had built the night watch to look inward. It needed to look out.

This chapter is what we built over the years, what it cost, where it failed, and what that evening changed.

### The Three Questions

Observability is a word that got inflated by vendors until it meant everything and nothing. Stripped back, it is the ability to answer three questions about a running system, in this order, at 3 AM, without deploying new code:

1.  **Is something wrong?** That is **alerting**, and it needs **metrics**: numbers over time.
2.  **Where?** That is **dashboards** and, for a request that touched many services, **traces**.
3.  **Why?** That is **logs**, the record of what each service was thinking at the moment it went wrong.

In the kitchen: metrics are the thermometers and the order count on the board, which tell you the kitchen is too hot or the queue too long. A trace is following one plate from the waiter's pad to the table and seeing which station it waited at. Logs are the chef's muttering, written down. You need all three, and you need them in that order, because a log you cannot find is noise, and a trace with nothing wrong is tourism.

### What We Measured, and With What

#### The Stack

The tools were the standard open-source set, and they stayed the standard set for the reason the rest of this book keeps giving. **Prometheus** scraped metrics from every service, every Node and every piece of infrastructure, on a fifteen-second interval, and stored them. **Grafana** drew the dashboards. **Loki** collected logs the same way Prometheus collected metrics, by label rather than by indexing every word, which is what made it affordable at our volume. **Alertmanager** turned Prometheus rules into notifications and routed them: Slack for most things, a phone call for the few that could not wait for anyone to look at Slack. **Sentry** caught application exceptions with their stack traces and grouped them, so that a bug thrown ten thousand times was one issue with a count, not ten thousand pages.

![Figure 21.1: The observability stack. Services emit logs to Loki, metrics to Prometheus and exceptions to Sentry; Grafana draws the dashboards, and Alertmanager turns Prometheus rules into Slack warnings or a phone call.](figures/fig-21-1.svg)


Grafana is the one piece with a history worth telling, because it is Chapter 9 again in miniature. We started on Grafana Cloud, their hosted service, because it took an afternoon and we had bigger problems. It was priced per active series and per gigabyte of logs, and both numbers only ever go up in a growing company, and so did the bill, until the month it crossed what the equivalent machines would have cost several times over. We moved Grafana, Loki and Prometheus onto our own hardware the same quarter we moved everything else in Chapter 20. The dashboards exported and imported without a change; that portability was the reason we had chosen an open-source tool in the first place, and the reason to choose one is always the day you leave.

#### The Four Signals That Mattered

Prometheus will happily collect ten thousand metrics, and the first version of our dashboards showed most of them, which is the same as showing none. The discipline that fixed it is old and comes from Google's SRE book: for every service a user touches, watch four things and almost nothing else.

- **Latency**, as percentiles, never averages. The average response time of the storefront was 40 milliseconds on the worst day we ever had, because the average is dominated by cache hits. The **99th percentile**, the slowest one request in a hundred, was the number that told us about stampedes, lock contention and dying disks, every time, before anything else did.
- **Traffic**: requests per second, per service, per region. This is the denominator for everything else, and it is also the graph that made Chapter 14's arithmetic possible after the fact.
- **Errors**: the fraction of requests returning a 5xx, per service and per region. A fraction, not a count, because a thousand errors a minute means something very different at ten thousand requests a second than at a hundred.
- **Saturation**: how full the thing is. CPU, memory and disk per Node; Postgres connections in use against the pool; Kafka consumer lag; Redis memory against `maxmemory`; replication lag. Saturation is the leading indicator; the other three are what happens after it hits 100.

The "morning dashboard" that earlier chapters kept mentioning was these four, for the storefront and for `core-api`, per region, on one screen, plus the handful of saturation gauges that had each caused an outage once: cache hit rate (Chapter 7), replication lag (Chapter 5), consumer lag (Chapter 9), certificate renewals pending (Chapter 18). Twelve panels. Anyone on the team could read it in ninety seconds, and did, every morning, with coffee, before opening Slack.

#### Labels, and the Trap Inside Them

Prometheus stores every unique combination of metric name and labels as a separate time series, and the thing that makes it powerful is also the thing that will take it down. A metric like `http_requests_total{service="storefront", region="bom1", status="200"}` is a few dozen series. The first time an engineer added `store_id` as a label, so that we could graph traffic per store, it became a few million, Prometheus's memory went vertical, and our monitoring died during the exact hour we needed it, which is the one kind of outage that is pure farce.

The rule we wrote on the wall afterwards: **a label is for a dimension with a small, fixed set of values.** Region, service, status code, Pod. Never a user, a store, an order, an IP or anything else with unbounded cardinality. Per-store traffic belongs in the analytics warehouse, not the monitoring system. We also set a hard limit on series per scrape target so that the next time somebody tried, their service's metrics were dropped rather than everyone's.

### Alerting: Who Gets Woken Up, and For What

Metrics are cheap. A page at 3 AM costs a person a night and, done badly enough times, costs you the person. The alerting rules went through three versions.

**Version one alerted on causes.** CPU above 80 percent. Disk above 85. Memory above 90. Pod restarts above five. Every one of these fired constantly, most of them for reasons that affected no customer, and within two months the on-call engineer had learned to acknowledge the phone and go back to sleep. An alert that is usually wrong trains people to ignore the one that is right. That is not a hypothetical; it is how the stampede in Chapter 7 went unnoticed for eleven seconds longer than it should have.

**Version two alerted on symptoms.** We deleted almost everything and kept rules that described a customer having a bad time: storefront error rate above 1 percent for five minutes; storefront p99 above 500 milliseconds for five minutes; order creation failures above 0.5 percent for two minutes; a region returning no traffic at all for three minutes, which means it is either dead or unreachable, and either way someone should look. The cause-level signals, the disk, the lag, the memory, became **warnings** that went to a Slack channel nobody was expected to read at night and everybody read in the morning. The paging alerts dropped from a dozen a week to one or two a month, and every one of them was real.

**Version three alerted on budgets.** This is the part with a vocabulary, and the vocabulary is worth learning because it changes conversations with the business. An **SLO**, a service level objective, is a promise stated as a number: the storefront serves 99.9 percent of requests successfully, measured over thirty days. The complement, 0.1 percent, is the **error budget**: the amount of failure you are allowed before you have broken the promise. For us, at our traffic, that was about forty minutes of total storefront unavailability a month. The alert then is not "errors are high right now" but **"at the current error rate, the month's budget will be gone in six hours,"** which pages someone, versus "at the current rate the budget will be gone in three days," which is a ticket for the morning. Burn-rate alerting, it is called, and it is the first alerting design I have used that was neither too noisy nor too quiet, because it pages in proportion to how fast you are breaking the promise rather than on any single number crossing a line.

The budget also settled an argument we had been having since Chapter 6. When the month's error budget was healthy, the team deployed freely, including Fridays. When it was mostly spent, deploys slowed down and the risky ones waited. Nobody had to win the "move fast versus be careful" debate any more; the budget decided, with a number, every day.

#### The Rotation

Eight engineers, one week each, a primary and a secondary. The rule for the pager was that if it rang, the person who answered had the authority to do anything the runbook said, including rolling back a deploy or failing over a region, without asking anyone. The rule for the morning was that every page produced a short written note: what fired, what was done, whether the alert was right. Once a quarter we read the notes and deleted every rule that had been wrong more often than right. The pager got quieter every quarter, and a quiet pager is the only honest measure of an alerting system.

### Logs and Traces: Finding Why

#### Logs by Label, Not by Word

Chapter 10 made every service write JSON to stdout, one object per line, and Loki is what that was for. Loki indexes only the labels on a log stream, service, region, Pod, level, and stores the lines themselves compressed and unindexed. Searching means picking the stream by label, then scanning its lines for the text you want. It sounds slower than indexing every word and in practice it is not, because you almost always know which service and roughly when, and it costs a tenth as much to run, which at terabytes a month is the difference between keeping logs and not.

Two conventions did more for debugging than any tool. Every log line carried a **request ID**, generated at the edge and passed through every service a request touched, so that one `grep` on one ID returned the whole story of one shopper's page load across the storefront, the cache, the catalog and `core-api`, in order. And every line carried the **store_id** as a field, not a label, so that "show me everything that happened to Gavran Misal between 8:25 and 8:35" was a single query. Those two fields turned logs from a haystack into a filing cabinet.

#### Tracing, Honestly

Distributed tracing, where every hop of a request is timed and drawn as a waterfall, is the third pillar in every talk and the one we used least. We instrumented the storefront and `core-api` with OpenTelemetry and ran a tracing backend, and the waterfall was genuinely useful about twice a year, both times for a latency problem where three services each swore they were fast and the trace showed the 400 milliseconds hiding in the handoff between two of them. The rest of the time the request ID in the logs answered the question for less. I include this because every observability vendor will tell you tracing is essential, and for a system shaped like ours, a dozen services with a clear request path, it was the nice-to-have, not the foundation. Metrics with good labels and logs with a request ID were the foundation.

### What That Evening Changed

Back to June 2025, and the question: why did Suumit know first?

Because every one of our probes stood inside the system. Pod healthy, service up, edge answering. The thing that was broken was the path a shopper took from a custom domain on the public internet to a store page, and nobody was walking that path except shoppers.

The fix was the oldest idea in monitoring and the one we had somehow skipped: **synthetic checks**. A small prober in every region, outside our clusters, that every thirty seconds did exactly what a shopper does: resolved a real custom domain, opened a TLS connection to it, requested the store page, and checked that the response was a 200 containing the store's name. Not our health endpoint; the real page, over the real domain, through the real certificate. A sample of a few hundred custom domains, rotating, plus the top fifty stores always. If more than a handful failed from more than one region for more than a minute, it paged, regardless of what every internal metric said.

![Figure 21.2: Inside and outside probes. Every check inside the system reports OK while the shopper's path through the custom domain fails; only a synthetic probe standing where the shopper stands sees it.](figures/fig-21-2.svg)


It would have caught that evening about twenty-five minutes before Suumit did. It has caught three things since that no internal metric saw, all of them in the seams: a DNS provider change that broke resolution for one TLD, an edge that was healthy and announcing but had lost its route to the certificate store, and a CDN configuration that served the right page with the wrong cache headers. In each case every service reported green, and the probe standing where the customer stood reported red.

The lesson is the one the whole chapter has been circling. **Monitor what the customer experiences, from where the customer stands, and treat your own services' opinion of their health as a hint.** A system that says it is fine is describing itself. Only the probe at the door is describing the shop.

### What It Cost

Observability is the part of the bill nobody plans for, so here is ours in round numbers, because it decided several of the choices above.

On the cloud, with a hosted Grafana and the hosted logging that came with it, monitoring was approaching **ten percent of the infrastructure bill**, priced per series and per gigabyte, both of which grew faster than revenue because every new region and every new service added both. Self-hosted, Prometheus, Loki and Grafana ran on three mid-sized machines per region plus a central pair for the long-term store, and the cost was those machines and about a day a month of one engineer. Loki's label-only indexing is what made the logs affordable; the same volume into a full-text engine would have needed five times the hardware, which is the honest reason we never ran Elasticsearch for logs despite already running it for search in Chapter 11.

The thing we did pay for was retention. Metrics at fifteen-second resolution for thirty days, downsampled to five minutes for a year, so that a graph of this year's Diwali could sit beside last year's. Logs for fourteen days, hot, then gone, except for the order and payment logs, which went to object storage for seven years because an accountant asked. The retention decisions were the only ones in this chapter that a non-engineer ever had an opinion about, and they were right to.

## Chapter 21: Key Takeaways

- **Observability answers three questions in order: is something wrong (metrics, alerts), where (dashboards, traces), why (logs). Build them in that order.**
- **Watch four signals per user-facing service: latency as p99, traffic, error rate as a fraction, saturation of the underlying resource. Twelve panels anyone can read in ninety seconds beat a thousand nobody reads.**
- **Never put an unbounded value (store, user, order, IP) in a metric label. Cardinality is what kills Prometheus, and it dies during the outage you need it for.**
- **Alert on symptoms, not causes. CPU at 80% pages nobody; error rate above 1% for five minutes pages someone. Causes are warnings for the morning.**
- **Define an SLO and alert on error-budget burn rate: page when the month's budget would be gone in hours, ticket when it would be gone in days. Let the budget decide how fast you deploy.**
- **Every log line carries a request ID propagated across services and the tenant ID as a field. One grep tells one shopper's whole story.**
- **Logs indexed by label (Loki) cost a tenth of logs indexed by word, which is the difference between keeping them and not.**
- **Run synthetic probes from outside, in every region, against real customer domains and real pages. Your services' own health is a hint; the probe at the door is the truth.**
- **Delete every alert that has been wrong more often than right, quarterly. A quiet pager is the only honest measure of an alerting system.**
- **Monitoring priced per series and per gigabyte grows faster than revenue. Choose open-source tools so the dashboards move with you the day you leave.**

## Chapter 22: The Time Machine: Backups and Disaster Recovery

### A Thursday Afternoon Drill

"Restore the production database to yesterday, 2:32:00 PM. On staging. You have an hour."

I said it to an engineer who had joined three weeks earlier, at four o'clock on a Thursday, with no warning, and then I went back to my desk and watched the clock. This was not a test of him. It was a test of us. Every quarter somebody who had never done it before got the same sentence, and the time it took them was the only number about our backups that I trusted.

He found the runbook. He found the credentials, which were in the right place. He ran the restore command against the archive and watched it pull the base backup from the week before and then replay a week of write-ahead log, every change the database had made, hour by hour, until 2:32:00 PM the previous day, and stop. Fifty-one minutes. He ran a query against the restored copy, and there was Gavran Misal's catalog exactly as it had been at 2:32 PM on Wednesday, including a product the owner had deleted at 2:40 and then asked us about.

That drill is the whole chapter. Everything else is how we got from a folder called `/backups` on the same disk as the database to a system that could rewind a terabyte of production to any second of the last month, on demand, by a person who had never done it before.

### What a Backup Is For

Chapter 3 left us with a nightly `pg_dump` into a folder on the database server and a weekly machine snapshot, and I was honest then that it was the floor. It is worth being precise about what a backup has to protect you from, because each threat wants a different backup, and the cheap one covers only the first.

1.  **A bad write.** A migration that drops the wrong column, a `DELETE` without a `WHERE`, a bug that sets every product's price to zero. The disk is fine; the data on it is wrong. You need a copy from *before* the mistake, and you need it to be from as close to the mistake as possible, because everything written after the copy is lost when you restore.
2.  **A dead disk or machine.** The data is fine until it is gone. You need a copy that is not on that disk, and a way to bring up a new machine from it.
3.  **A dead provider, region or account.** The cloud region has an outage, or the account is suspended, or the provider loses the drive. You need a copy somewhere that fails independently of everything else you run.
4.  **A hostile actor.** Someone with access, from outside or inside, deletes the data and the backups together. You need a copy that the credentials used in production cannot delete.

The folder on the same disk covered the first, badly, because the nightly dump could be twenty-three hours stale. The snapshot covered the second, a week stale. Nothing covered the third or fourth. Four out of four is where this chapter ends.

### The Two Numbers

Every conversation about backups becomes concrete the moment you write down two numbers.

**RPO, the recovery point objective**, is how much data you are willing to lose, measured in time. A nightly dump has an RPO of twenty-four hours: restore from it and the day's orders are gone. **RTO, the recovery time objective**, is how long you are willing to be down while you restore. A 2GB dump restored in minutes; a 500GB dump takes most of a day to `psql` back in, and nobody who has watched it will ever forget the feeling.

Ours, once we wrote them down, were an RPO of **one minute** and an RTO of **one hour** for the main database. Sellers could forgive losing the last sixty seconds of orders after a disaster, with an apology. They could not forgive a day. And the business could survive an hour dark, barely; it had, in Chapter 1. Those two numbers ruled out `pg_dump` as the primary backup the moment we wrote them, because no dump of a large database can give you a one-minute RPO, and no restore of one gives you an hour RTO. We kept the dumps, for reasons I will come to. The real backup had to be something else.

### Point-in-Time Recovery

Chapter 5 introduced the **write-ahead log**: before Postgres changes anything on disk, it writes a description of the change to an ordered journal, and replicas work by replaying that journal. The insight behind modern Postgres backups is that if you keep every segment of that journal forever, you have a recording of every change the database has ever made, and you can replay the recording to any moment you like. That is **point-in-time recovery**, PITR, and it is built from two pieces.

**A base backup** is a copy of the database's files, taken while it is running, using `pg_basebackup` or a tool wrapped around it. It is inconsistent on its own, because the files changed while you were copying them, which is fine, because the WAL records how to make it consistent.

**Continuous WAL archiving** is Postgres handing you every 16MB WAL segment as it finishes writing it, through a setting called `archive_command`, which runs a program of your choice with the segment's path. Your program copies it somewhere safe. If the database is quiet, `archive_timeout = 60s` forces a segment out every minute regardless, which is exactly where our one-minute RPO came from: at worst, sixty seconds of changes were sitting in a segment that had not been shipped yet.

To restore, you take the most recent base backup, point Postgres at the archive, set `recovery_target_time = '2025-03-12 14:32:00+05:30'`, and start it. Postgres replays segments from the archive until it reaches that second and stops, and you have the database as it was then. Not as it was at the last nightly dump. As it was at any second you choose.

![Figure 22.1: Point-in-time recovery. A weekly base backup plus a chain of WAL segments, one at least every minute, replayed in order until recovery_target_time and then stopped.](figures/fig-22-1.svg)


We used **pgBackRest** to run all of it, because writing your own `archive_command` is the kind of thing that works until the day it matters. It took the weekly full base backup and nightly incrementals, shipped every WAL segment to object storage as it closed, compressed and encrypted them, verified checksums, expired old backups on a schedule, and, most importantly, did the restore with one command and a target time. The engineer on that Thursday ran one command. That is the point of the tool.

#### Where the Archive Lived

The archive went to **S3** from the day we were on AWS, in a bucket in a different region from the database, because threat number three on the list is a region, and a backup in the same region as the thing it backs up is a backup that fails with it. Weekly full plus nightly incremental plus a month of WAL came to a few terabytes, which on S3 was a few hundred dollars a month: cheap, until you restore.

Restoring is a download, and a download pays the egress charge from Chapter 12. A full restore of the database pulled a terabyte out of S3 and cost about ninety dollars. Fine once. Our quarterly drills and a nightly automated verification, below, pulled it out every day. The restore bill overtook the storage bill, which is the sort of arithmetic this book keeps arriving at.

When the databases moved to our own metal in Chapter 20, the archive moved to **Wasabi**, an object storage provider that speaks the same S3 API, charges about seven dollars a terabyte a month, and charges nothing for downloading. pgBackRest did not notice the difference beyond a new endpoint in its config. The archive also now lived with a provider that had nothing to do with the data centers running the databases, which was threat number three handled properly for the first time: a provider that goes down takes the database or the backup, never both.

#### The Backup Nobody Can Delete

Threat four, the hostile actor, is the one teams skip, and the one that makes the news. If the credentials on the database server can write to the backup bucket, they can delete from it, and a person who gets onto that server can erase the database and its history together.

Two settings closed it. The credentials the database used could **write and read the bucket but not delete** from it; expiry of old backups ran from a separate, locked-down job with its own key. And the bucket had **object locking** turned on, a feature of S3 and Wasabi both, which makes an object undeletable by anyone, including the account owner, until a retention period has passed. Ours was thirty-five days. For thirty-five days after it was written, every WAL segment and every base backup was physically impossible to remove, whatever anyone's credentials said. An incident in December 2025 taught us this the hard way; it should have been there from the start.

### Restores Are the Backup

A backup that has not been restored is a hope. The failure mode is universal and I have met it at three companies: backups run green for two years, then the day comes and the archive is missing a segment, or the encryption key was rotated and the old one gone, or the restore takes fourteen hours instead of one. The only defence is to restore constantly, so that a broken backup is found on a Tuesday afternoon and not during the disaster.

We did it two ways.

**Every night, a machine restored yesterday automatically.** A scheduled job on a spare server pulled the latest base backup and WAL from the archive, restored to midnight, and then ran a handful of checks: does the database start, does `SELECT count(*) FROM orders` match the number production reported at midnight within tolerance, does the newest order's timestamp fall within a minute of midnight, can the storefront's heaviest query run against it. The result went to the same Slack channel as every other morning signal from Chapter 21. Red meant the backup was broken and we had until the next disaster to fix it. It went red four times in three years. Twice the archive bucket's credentials had expired. Once a Postgres minor upgrade had changed the WAL format and the restore tool needed the matching version. Once a disk on the restore machine had filled. All four would have been found during a real restore, at the worst possible moment, had the nightly job not existed.

**Every quarter, a human did it cold.** The Thursday drill. Different person each time, no help, the clock running, restore to a specific second on staging. The result was written down: who, how long, what went wrong. The first drill took three and a half hours, because the runbook assumed knowledge nobody new had. The one that opened this chapter took fifty-one minutes, and the runbook by then was a page.

The restore time was also what our RTO really was, regardless of what we had written down. A terabyte restore from a weekly full plus a week of WAL took forty to sixty minutes on our hardware, most of it WAL replay. When the database grew to the point where that approached the hour, we moved to daily differentials, so the replay never had more than a day of changes to apply. The drill told us when; a number on a page would not have.

### Why We Kept pg_dump

The PITR archive was the backup. We still ran a `pg_dump` every night, from the replica as in Chapter 5, into the same bucket, kept for ninety days, and here is why.

A physical backup like pgBackRest's is a copy of the database's files, for a specific major version of Postgres, restored whole or not at all. A logical dump is SQL: plain text, any version, any single table. When a seller deleted a product and wanted it back, nobody restored a terabyte to a point in time. Someone pulled last night's dump of the `products` table, found the row, and inserted it. When a migration mangled one table's data, the dump of that one table came back in minutes. And when, years later, someone needed to know what the schema had looked like in 2021, a dump opened in a text editor and the physical backup did not.

**PITR for disasters; dumps for mistakes.** They are different tools for different lines of the threat list, and the second is used a hundred times for every one use of the first.

### Everything Else

The main database was the thing we could not lose. The rest of the architecture divided into two piles, and deciding which pile each system belonged in was most of the work.

**Rebuildable, so not backed up.** Redis, from Chapter 7, was a cache; lose it and the database refills it. The Elasticsearch index from Chapter 11 was built from Postgres by Kafka and could be rebuilt from Postgres by Kafka, in a few hours, and we had done so twice for schema changes; backing it up would have been paying to store a copy of something we already stored. Kafka's topics held events that had already been applied; retention did the job of deletion for us. The Kubernetes clusters from Chapter 13 were defined entirely in Git, which Chapter 24 explains, and a cluster was recreated from its repository, not from a backup of it. For every one of these, the backup was **the ability to rebuild, tested** the same way the database restore was: we had rebuilt each of them at least once on purpose.

**Irreplaceable, so backed up.** Product images in object storage, Chapter 4's chain from a disk to Spaces to S3 and eventually Wasabi, were the second thing we could not lose, because a seller's photographs exist nowhere else; a deleted bucket is a million stores with blank catalogs. That bucket had **versioning** on, so an overwrite or a delete kept the previous object for ninety days, and a nightly job replicated it to a second bucket with a second provider. The Git repositories, which held the entire definition of the infrastructure, were mirrored nightly to a bucket as bare clones, because a hosting provider's outage during a disaster is exactly when you need the repository most. Secrets, encrypted, with the key held in two places by two people. And the Grafana dashboards and alert rules from Chapter 21, exported nightly to Git, after we lost a day rebuilding them once from memory.

![Figure 22.2: What lives where. The database, Kubernetes and the image bucket in our data centers; the WAL archive, image replica and git mirrors at Wasabi; the repositories on GitHub, each with a different provider.](figures/fig-22-2.svg)


The rule for the second pile: **if it was created by a human and cannot be regenerated by a program, it is backed up to a different provider, and the restore is tested.** Everything else is a cache of some kind, and the test is a rebuild.

### The Plan, on One Page

Disaster recovery is the plan for using all of the above when something has actually gone wrong, and the plan has to fit on a page because it will be read by a frightened person at 3 AM. Ours listed, for each system: what it was backed up to, the RPO and RTO as measured by the last drill rather than as hoped, the one command to start a restore, and who to call. A table of eight rows.

It also listed the three scenarios we had actually rehearsed, with the time each took. **One database server dies**: promote the replica, Chapter 5, under five minutes, no restore needed. **One data center is lost**: traffic fails over to the others, Chapters 17 and 25, in about a minute, and the regional database is rebuilt from the Mumbai primary. **The primary database is corrupt or destroyed**: restore from the archive to a new machine to the last good minute, the Thursday drill, within the hour. Everything not on that list, we had not rehearsed and would be improvising, and the plan said so.

The first time I read a disaster recovery document, years before any of this, it was forty pages and had never been opened during an incident. Ours was one page and was opened in every drill. That is the right length. The backups are the system. The drills are the test. The page is where the two meet at 3 AM.

## Chapter 22: Key Takeaways

- **Write down RPO (data you can lose, in time) and RTO (time you can be down) before choosing a backup method. A nightly dump is a 24-hour RPO and, past a few tens of GB, a multi-hour RTO.**
- **Point-in-time recovery = a base backup plus continuous WAL archiving. `archive_timeout = 60s` makes your worst case one minute of lost writes; `recovery_target_time` restores to any second.**
- **Use a tool (pgBackRest, WAL-G, Barman) for PITR, not a hand-written `archive_command`. The restore must be one command, runnable by someone who has never done it.**
- **Keep the archive with a different provider, or at least a different region, from the database. A backup that fails with the thing it protects is not a backup.**
- **Object storage egress makes restores expensive; a restore-heavy archive belongs on a provider with free egress (Wasabi: ~$7/TB/month, $0 download).**
- **Production credentials must be able to write the backup bucket but not delete from it. Turn on object locking so nothing can remove a backup inside the retention window, whatever the credentials.**
- **Restore automatically every night to a scratch machine and verify row counts and timestamps. A backup that has never been restored is a hope, and the nightly restore finds expired credentials, version mismatches and full disks on a Tuesday instead of during the disaster.**
- **Run a cold restore drill quarterly with a different engineer each time; the measured time is your real RTO. When it approaches the target, add daily differentials so WAL replay never exceeds a day.**
- **Keep logical dumps alongside PITR: PITR restores whole databases after disasters; dumps restore one table or one row after mistakes, which happens a hundred times more often.**
- **Sort every system into rebuildable (cache, search index, clusters defined in Git) or irreplaceable (database, user uploads, repositories, secrets, dashboards). Back up and test-restore the second; rehearse rebuilding the first.**
- **Turn on versioning and cross-provider replication for user-uploaded objects. A deleted bucket of product images is unrecoverable by any other means.**
- **The DR plan is one page: per system, where the backup is, measured RPO/RTO, the one restore command, who to call, and which scenarios have actually been rehearsed.**

## Chapter 23: The Spotlight: From Accidental CTO to Tech Leader

For years, my world was a black screen with green text. My battles were fought in silence, against crashing servers and failing databases. Our successes were measured by uptime graphs and falling latency numbers. We had built an incredible machine, but we had built it in the dark.

But as our platform grew, the world started to take notice. The whispers about Dukaan's incredible performance and our innovative edge network started to get louder. And one day, the spotlight found me. This is the story of a new kind of trial by fire - one that had nothing to do with servers, and everything to do with facing my own deep-seated fears as a self-taught engineer.

### The Invitation and the Impostor

The email landed in my inbox on a Tuesday afternoon. The subject line was simple: "Invitation: Scaler Podcast with Arnav Gupta."

My heart started pounding.

For anyone in the Indian startup ecosystem, Arnav Gupta and the Scaler Podcast were legendary. Arnav is a hardcore, first-principles engineer, a highly respected leader who doesn't shy away from calling a fad a fad. His podcast was a three-hour, no-holds-barred deep dive into the nuts and bolts of technology. It was a true nerd-out session.

And the guest list... the guest list was the stuff of legends. The previous guests were:

- **Amod Malviya:** The legendary CTO of Flipkart and Co-founder of Udaan.
- **Jitendra Agrawal:** Global CTO of CARS24 and a former VP at Hotstar.
- **Jacob Singh:** The former CTO of Grofers (now Blinkit) and CTO-in-residence at Sequoia Capital.

These weren't just CTOs; they were the founding fathers of Indian tech. The architects of the systems we all aspired to build. They were IITians, brilliant minds with deep, theoretical knowledge of computer science.

And the fourth guest was supposed to be me.

I'll be honest with you. My first reaction wasn't excitement. It was pure, cold, gut-wrenching fear. **I was shit scared.**

The impostor syndrome that had been a quiet companion throughout my career was now screaming in my ear. Who was I to sit in that chair? I was the commerce kid from Bihar. The guy who couldn't afford to study for his CA exams. The self-taught coder who learned PHP at a dining table in Virar after the night shift and figured out system design by watching things break at 3 AM.

I had zero theoretical knowledge of the concepts they teach you in college. If Arnav asked me to explain the CAP Theorem from a textbook definition or to calculate the Big O notation of an algorithm on a whiteboard, I would freeze. I would be exposed as a fraud.

This wasn't just about me. The stakes were immense. I would be representing Dukaan. I would be representing my entire engineering team, a group of incredibly talented people who had put their trust in me. Any mistake I made, any dumb thing I said, would reflect poorly on all of them. It would damage our reputation in the tech community and undo all the hard work we had done to build our brand.

My first instinct was to politely decline. To stay in the shadows where I was comfortable.

But then I thought about our journey. I thought about our incredible edge network, our cost-saving migration to bare metal, our sophisticated observability platform. We had a story to tell. A real, in-the-trenches story of building something world-class. If I was too scared to tell it, who would?

This wasn't about me anymore. It was about us. It was about Dukaan. It was a responsibility.

With my heart in my throat, I replied to the email: "I'd be honored to."

### The Three-Hour Nerd Talk

The days leading up to the podcast were a blur of anxiety. I didn't try to cram computer science textbooks; I knew that would be a fool's errand. Instead, I decided to lean into my only real strength: the story. I wouldn't try to be the smartest academic in the room; I would be the most authentic builder. I gathered our architectural diagrams, the Grafana dashboards from the Shark Tank spike, and the cost-saving charts from our bare-metal migration. I wouldn't be quoting theory; I would be presenting evidence from the trenches.

I walked into the studio, my heart pounding. The setup was professional, the lights were bright, and Arnav Gupta greeted me with a firm handshake. He was exactly as I had imagined: sharp, intense, and deeply technical. The moment we started talking, however, my fear began to melt away.

He wasn't there to quiz me on algorithms. He was a builder, and he wanted to talk to another builder. The questions were not abstract; they were real. We started right at the beginning, with the story of the **512MB DigitalOcean droplet** that once powered our entire company and how it crashing at 3 AM was my first real lesson in scaling.

The conversation that followed wasn't an interview; it was a three-hour, deep-dive nerd talk between two techies who were obsessed with solving hard problems. I forgot about the cameras and the audience. I was just talking to a fellow engineer, sharing the stories from this book.

My supposed weakness - my lack of formal training - became my superpower. I couldn't fall back on complex jargon, so I had to explain things from first principles, using the same simple analogies I had used to understand them myself.

- When Arnav asked why we needed our own edge network when CDNs and edge functions exist, I didn't give a lecture on consistency models. I used **Maggi**. The packet is static content and Zepto delivers it in ten minutes; the cooked plate is dynamic content and nobody on earth delivers that in ten, because you would need boiling water in every neighbourhood and the ingredients are all in one kitchen. It is the explanation in Chapter 16, and it was born in that studio, because a smart non-specialist was asking and I had to make it click in one go.
- We deep-dived into **why we were putting servers in seven Indian cities** when every cloud offered one, and into the economics of owning hardware rather than renting it, the argument of Chapter 20.
- We talked about the magic of how we issue **SSL certificates on the fly** for our sellers' custom domains on the very first request, a piece of edge engineering our team is incredibly proud of.
- The conversation even shifted to the philosophy of building teams and the great debate on **DSA (Data Structures & Algorithms)** in interviews. I shared my honest, street-smart perspective: I can Google a sorting algorithm, but I can't Google the grit to fix a production database crash at 3 AM. We valued building and learning by doing, a philosophy that resonated deeply.

I was just telling our story. When the three hours were up, I was mentally exhausted but felt a sense of relief. I had survived. I had told our story truthfully. Now, it was up to the world to judge.

#### The Airport Moment

The podcast went live a week later. I was nervous, but the reaction from the Indian tech community was immediate and overwhelmingly positive. The comments on Twitter and LinkedIn weren't about my lack of a degree; they were about the real-world problems we had solved. Engineers were excited by the practical, no-nonsense approach we had taken to building our systems.

The most surreal moment came a few weeks later. I was at the airport, waiting to board a flight. A young guy walked up to me, looking a bit hesitant.

"Excuse me, sir," he said. "Are you Subhash Choudhary?"

I nodded, surprised.

"Sir, I saw your Scaler podcast," he said, his face lighting up. "It was amazing. The way you explained the edge network was just incredible. Thank you."

I was stunned. For the first time, I was being recognized in public, not as a founder, but as an engineer. The boy from Bihar who felt like an impostor at his first job was now being thanked for his technical insights at an airport. It was a deeply emotional and validating moment. The fear that had gripped me for weeks was gone, replaced by a quiet sense of belonging.

The personal recognition was surreal, but the real impact of the podcast was about to hit us back at the office. It had just lit a giant beacon for the best engineers in the country.

### The Beacon and the Echo

The personal validation of the "airport moment" was a profound experience. But the true, lasting impact of that three-hour conversation was not on my ego; it was on our company, and it echoed back to us in ways we never expected.

In the hyper-competitive world of tech startups, there is one currency that is more valuable than venture capital: **engineering talent**. Before the podcast, we were just one of many startups trying to convince smart people to join our mission.

After the podcast, everything changed. We had lit a beacon.

#### The Flood of Talent

Our careers page, which used to get a steady trickle of applicants, became a flood. My own LinkedIn inbox was overflowing with messages from senior engineers from some of the best product companies in India. But the change was in the *quality* and *intent* of the conversations.

The podcast had acted as a three-hour, in-depth advertisement for the kind of hard, interesting problems we were solving. Top-tier engineers aren't just looking for a job; they're looking for a challenge. As one comment on the video put it, the podcast was an **"informal system design class."** We were no longer just a startup with a great product; the community was saying that **"from a tech perspective, this company looks great."**

Our hiring process transformed. The podcast became our ultimate filter and magnet. The ultimate compliment, and the reason so many reached out, was captured in a simple comment: **"Who wouldn't want to work with such a CTO."**

#### The Validation of the "Street Smart" CTO

For me, personally, the most powerful feedback was the validation of my unconventional journey. The impostor syndrome I had carried for years, the fear of being the "commerce kid" in a room full of CS grads, began to dissolve as I read the comments.

People didn't care about my degree. They cared about the real-world problems we had solved. They called me a **"raw, knowledgeable, street smart CTO"** and an **"engineer in true sense."** One comment that hit me hard was, **"Impressed by this guy !! How he switched from non-tech background to tech background with all the nitty gritty!!"**

Another one put it all into perspective: **"English is the problem for me and so many people i think. I was surprised to see here but he achieved this much gives me confidence."** It was a humbling reminder that my story wasn't just my own; it was a source of inspiration for countless others who felt like outsiders in this industry.

#### The Birth of This Book

The podcast was long - over three hours. I was worried no one would watch. But a comment that kept appearing was some version of: **"Initially I was like, who is gonna watch such a long video, but as I watched, didn't realised when the time passed."** We had created something engaging, something that people felt was a "delightful conversation."

But one comment, in particular, planted a seed that would eventually grow into the book you are holding in your hands.

A viewer named Haridarshan Choudhary wrote: **"...one can create a system design book out of the topics covered throughout the interview."**

When I read that, a lightbulb went on. He was right. The community wasn't just entertained; they were learning. They saw the value in a story told from the trenches. That comment, and the dozens like it, was the final push I needed. It was the validation that this story - the story of a regular guy figuring things out through trial by fire - was a story worth telling in full.

In many ways, that podcast was the first draft of this book. It proved that telling your story, honestly and authentically, is the most powerful thing you can do - for your company, for your community, and for yourself.

### What the Spotlight Changed

The podcast changed how the world saw me. It also changed what my job was, and I would be leaving something out if I ended the chapter on the airport.

Until roughly that point, I had been the CTO in the way Chapter 13 describes: the highest-paid, most-stressed dockworker. I wrote the Nginx configs. I ran the migrations. I was on the pager. The company's technical knowledge lived substantially in one head, and the Scaler conversation made me realise, somewhere in hour two, that I was explaining systems nobody else at Dukaan could have explained end to end. That is not a compliment to the CTO. It is a risk to the company.

So the beacon cut both ways. It brought us engineers who were better than me at the things I had taught myself, and my job became getting out of their way while making sure they could not drown. Three things changed in the year after.

**I stopped being the only one who knew.** Every system in this book got a written runbook, and every runbook was tested by someone who had not written it, under supervision, until they could run it alone. Dipen could rebuild Kafka. The storefront team could promote a database. The on-call rotation grew from one name to eight, and the night I was not called for the first time during an incident was a better night than any uptime graph.

**I started teaching on purpose.** The thing the podcast had done by accident, explaining the system from first principles to a sharp outsider, became a weekly habit inside the company: an hour where one engineer explained one part of the architecture to everyone else, with the rule that it had to be understandable to the newest hire. The Maggi explanation, the kitchen, the bouncer at the database club: most of the analogies in this book were sharpened in that room, by engineers who told me when they did not land.

**I kept the question.** The TEDx talk I gave a while later had a title that was really a question, the one I had been asking since the fourth desk at Zenith: *what do I learn now?* I did debit and credit in 10+2. By the time of that talk, around two hundred engineers, many from the best institutes in the country, worked on the thing I had started on a 512MB Droplet, and the only reason that was not absurd was that I had never once decided I knew enough. The spotlight did not change that. It just made it harder to pretend I was still the trainee in the back row, which, it turned out, was the pretence I most needed to drop.

## Chapter 23: Key Takeaways

- **A three-hour public technical conversation turned a trickle of applicants into a flood of senior engineers from top product companies. Talk about the problems you solve, in detail, where engineers can hear it.**
- **Prepare for a technical interview with evidence, not definitions: architecture diagrams, the Grafana dashboards from the spike, the cost charts from the migration.**
- **Every system got a written runbook, and every runbook was tested by someone who had not written it, under supervision, until they could run it alone.**
- **The on-call rotation grew from one name to eight. The first incident the CTO was not called for is the measure that the knowledge has left one head.**
- **A weekly architecture hour: one engineer explains one part of the system to everyone, and it must be understandable to the newest hire. Analogies that fail in that room are dropped.**
- **Hire for building and learning by doing; a sorting algorithm can be looked up, the habit of fixing a production database at 3 AM cannot.**

## Chapter 24: The Autopilot: CI/CD for a Global Network

We had reached a state of operational nirvana. Our global, self-hosted, bare-metal Kubernetes infrastructure was fast, resilient, and cheap. Our observability platform gave us unprecedented insight into every corner of our complex system. We had built a Formula 1 car, and we had the live telemetry to prove it.

But there was one part of our process that was still painfully manual, slow, and human. The process of actually getting a new version of our software from a developer's laptop and onto our global fleet of nine Kubernetes clusters.

The very thing that made our system so resilient - its distributed, multi-regional nature - also made it a nightmare to update. This chapter is about building the final piece of our modern infrastructure: a fully automated, global deployment pipeline that could act as the autopilot for our entire system.

### The Pain of Nine Deployments

A new version of our storefront-service was ready. It had a bug fix and a small performance improvement. In the old days, deploying this would have been a single command. Now, it was a high-stakes, hour-long ceremony that I had to perform myself.

My terminal window would be open, and I would begin the manual, region-by-region rollout.

- First, I'd connect to our European cluster: kubectl config use-context frankfurt.
- I'd run the command to apply the new YAML file: kubectl apply -f storefront-v2.3.yaml.
- Then, I would stare. I'd watch our Grafana dashboards for Frankfurt, monitoring the error rates, CPU usage, and latency for at least five minutes to make sure the new version was stable.
- Okay, Frankfurt looks good. Now for America. I'd switch contexts: kubectl config use-context ohio.
- I'd run the same apply command.
- Then I would stare at the Ohio dashboards for five minutes.
- I had to repeat this nerve-wracking process **nine times**. One for each of our global clusters.

The process was horribly inefficient and fraught with risk.

- **It was slow:** A single, simple deployment took over an hour of a senior engineer's focused time.
- **It was inconsistent:** What if I got distracted by a Slack message after deploying to the fifth cluster and forgot to do the rest? We would have different versions of our code running in different parts of the world, a logistical nightmare.
- **It was risky:** What if I accidentally typed the wrong filename and deployed an old version to one region? The entire process was dependent on me, a human, not making a single mistake.

The breaking point came during a routine deployment. I accidentally applied a configuration meant for the storefront to our api-service in the Singapore cluster. It caused a brief but real outage for all our users in Southeast Asia. We fixed it in ten minutes, but the damage was done.

Suumit saw the dip in the sales charts. "What happened in Singapore?" he asked. I explained the human error. "We can't operate like this," he said. "The process needs to be foolproof. It needs to be automated."

#### A Manual and Error-Prone Process

We had a state-of-the-art, self-healing production environment. But our process for *changing* that environment was a fragile, manual relic of our past. It wasn't scalable, it wasn't reliable, and it created a key-person dependency on whoever was brave enough to run the deployment.

We needed a system that treated our nine clusters as a single, logical unit. We needed a pipeline that could take a developer's approved code and automatically, consistently, and safely deliver it to our entire global fleet without a human having to touch a single server. We needed a true CI/CD pipeline.

### The Assembly Line and the Delivery Truck (CI/CD)

To solve our painful deployment problem, we needed to build a true assembly line for our code. The industry term for this is **CI/CD**, and it represents a philosophy that would completely transform how we ship software.

#### CI and CD

CI/CD stands for Continuous Integration and Continuous Deployment (or Delivery). It sounds complex, but it's two simple ideas working together.

**CI: Continuous Integration (The Quality Control Station)**

Continuous Integration is the practice of developers frequently merging their code changes into a central repository. After each merge, an automated process kicks off to build and test the application.

- **Analogy:** Think of it as the **quality control station** at the very beginning of our car factory's assembly line. Every time a new batch of raw steel (a developer's code) arrives, a robot automatically takes a sample and runs a series of stress tests on it (unit tests, linting). If the steel is impure or has a flaw, it's immediately rejected and sent back to the supplier before it can ever be made into a car part.
- **The Goal:** The primary goal of CI is to catch bugs, regressions, and integration issues early and automatically. It ensures that the main codebase is always healthy and in a working state.

**CD: Continuous Deployment (The Automated Delivery Fleet)**

Continuous Deployment takes the output of a successful CI process and automatically deploys it to production.

- **Analogy:** This is the **automated delivery system** at the end of the factory line. The moment a brand-new car rolls off the assembly line and passes its final 100-point inspection (the CI process), a fleet of autonomous, self-driving trucks is already waiting. They automatically load the car and deliver it directly to the correct showrooms around the world, without a human driver ever touching a steering wheel.
- **The Goal:** The primary goal of CD is to make the release process a fast, reliable, and low-stress "non-event." By deploying small changes frequently, the risk of any single deployment causing a major outage is dramatically reduced.

#### The CI Pipeline: GitHub Actions

For the first part of our pipeline, Continuous Integration, we used a tool called **GitHub Actions**. Since all our code was already hosted on GitHub, this was a natural choice. It allowed us to define our automation workflows in a simple YAML file right alongside our code.

We configured a GitHub Actions workflow that would automatically trigger every time a developer opened a Pull Request. This was our new, automated quality control station.

- **Code is Pushed:** A developer finishes their work on a new feature and opens a Pull Request.
- **Automated Tests Run:** The moment the PR is opened, GitHub Actions spins up a clean, temporary virtual server, checks out the code, and runs our entire suite of automated tests. If even a single test fails, the Pull Request is marked with a big red "X" and is blocked from being merged. This was our first line of defense.
- **Code Linting:** The workflow also ran a "linter," a tool that automatically checks the code for style errors and common mistakes. This kept our codebase clean and consistent.
- **Build Docker Image:** If all the tests and checks passed, the pipeline would perform the most critical step: it would use the Dockerfile in the repository to build a new, fresh Docker image for our application.
- **Push Image to Registry:** The final step. The newly built, fully tested Docker image (e.g., dukaan/storefront:v2.3.1) was "tagged" with a unique identifier and pushed to our central container registry (Amazon ECR).

The output of our CI pipeline was a single, immutable, production-ready artifact: a Docker image. We now had an automated and completely reliable process for building our "shipping containers." The CI half of the equation was solved.

We had perfected our factory for building high-quality cars and stocking them in the warehouse. Now we needed to build the fully autonomous, global delivery truck fleet. We needed to solve the Continuous Deployment problem.

### The Autopilot (GitOps with Argo CD)

Our CI pipeline with GitHub Actions was a masterpiece of automation. It took a developer's raw code and reliably produced a single, tested, and trusted artifact: a new Docker image, safely stored in our container registry. We had perfected the factory that built our high-quality cars.

But the cars were still sitting in the warehouse. We still faced the problem of how to deliver this new image (dukaan/storefront:v2.3.1) to our nine global Kubernetes clusters. The old, imperative way would be to write a script that runs a kubectl set image... command nine times. This is still a manual push, and it's still risky.

We needed a more elegant, reliable, and automated approach. We found it in a powerful philosophy called **GitOps**.

#### GitOps

GitOps is a revolutionary way to think about Continuous Deployment for cloud-native applications. The core idea is simple but profound: a **Git repository is the single source of truth** for the desired state of your entire production environment.

To make a change to your infrastructure, you don't SSH into a server or run kubectl commands from your laptop. You change a configuration file in a Git repository, open a Pull Request, and get it reviewed and merged. An automated agent then ensures that your live environment matches the state described in the Git repository.

- **Analogy:** Let's go back to our orchestra.
  - **The Old Way (Imperative):** We would walk up to the conductor (Kubernetes) and verbally tell them, "Please change the sheet music for the violin section to version 2.3.1." This is a direct, manual command that isn't easily tracked or audited.
  - **The GitOps Way (Declarative):** There is a **master library of sheet music** (our Git repo) that is the single, official source of truth for the entire concert. To make a change, we go to the library, replace the old violin sheet music with the new version, and have it officially approved and stamped (a merged Pull Request). We *never* talk to the conductor directly. Instead, a dedicated **librarian** (our GitOps agent) is constantly watching the master library. The moment they see a newly approved piece of music, they automatically run a copy over to the conductor, who then makes the orchestra play it.

This process is pull-based, auditable, and incredibly safe.

#### Argo CD

The "librarian" we chose for our system was an open-source GitOps tool called **Argo CD**.

Argo CD is a controller that runs inside your Kubernetes clusters. Its only job is to continuously monitor a Git repository and compare the state defined there with the actual state running in the cluster. If it detects a difference, it automatically takes action to sync the two, ensuring the cluster always mirrors the source of truth in Git.

Here's how we implemented our new, fully automated deployment pipeline:

- **Create a Config Repo:** We created a brand new, separate Git repository called dukaan-infra-configs. This repository contained no application code. It only contained the Kubernetes YAML files (our "sheet music") for all of our services, organized into folders for each of our nine regions.
- **Install Argo CD:** We installed the Argo CD agent into each of our nine Kubernetes clusters. We then configured each agent to watch its specific folder in our new config repo. The Frankfurt agent watched the frankfurt/ folder, the Ohio agent watched the ohio/ folder, and so on.

#### A Deployment Is a Merged PR

With this system in place, our deployment process became a thing of beauty, simplicity, and safety.

- A developer wants to release version v2.3.1 of the storefront.
- Our CI pipeline on GitHub Actions runs its tests, builds the image, and pushes dukaan/storefront:v2.3.1 to our container registry. This part is unchanged.
- **The New Step:** The final step of the CI pipeline is now to use a script to automatically open a Pull Request to our dukaan-infra-configs repository. This PR proposes a single, simple text change: in all nine of our storefront-deployment.yaml files, it changes the line image: dukaan/storefront:v2.3.0 to image: dukaan/storefront:v2.3.1.
- **The Human Checkpoint:** A senior engineer or a release manager now looks at this PR. This is the final human gate. They aren't running complex commands; they are reviewing a simple, auditable text change. They can see exactly what's changing and where. They add their approval and click **"Merge."**
- **The Magic:** The moment the PR is merged, the magic begins. The Argo CD agents in all nine clusters detect that the "sheet music" in the official library has changed.
- Each agent compares the new desired state from Git with the current running state in its cluster. It sees a discrepancy: Git says to run v2.3.1, but the cluster is still running v2.3.0.
- Argo CD declares the cluster "OutOfSync" and automatically takes action to fix it. It effectively runs the kubectl apply command *inside the cluster*, triggering Kubernetes's safe, rolling update to the new version.

![Figure 24.1: The GitOps pipeline. A push triggers GitHub Actions, which tests, builds and pushes the image, then opens a PR to the config repo; once a human merges it, Argo CD syncs the nine clusters.](figures/fig-24-1.svg)


This happens automatically across our entire global fleet. We had built a true autopilot. The hour-long, stressful, manual deployment ceremony was now a calm, auditable Git merge, and about ten minutes later the whole world was on the new version.

### What the Autopilot Learned the Hard Way

An autopilot is a machine for doing the same thing nine times without getting bored. It is also a machine for making the same mistake nine times without getting scared. The year after Argo CD went in, we taught it the things a careful human had been doing without noticing.

#### Waves, Not Blasts

The first version synced all nine regions the moment the PR merged. That is exactly what we had promised ourselves we would never do again after Chapter 8, where the whole point of `split_clients` was to put 10 percent of the world on new code before the other 90. A bad image shipped to nine regions at once is a global outage with a Git commit as its cause, and we produced one within a month: a storefront build with a broken template tag that rendered every store page blank, everywhere, for the four minutes it took to merge the revert.

So the rollout became **waves**. Argo CD applies resources in the order of a `sync-wave` annotation, and we used it across regions: wave one was the smallest region, the one with the fewest shoppers at that hour; wave two was two mid-sized regions; wave three was everything else. Between waves, nothing human happened. Instead, **Argo Rollouts**, a companion controller, ran an **analysis**: for ten minutes after each wave it queried Prometheus for the new version's error rate and p99 latency and compared them with the old version still serving beside it. If the new Pods were worse by more than a threshold, the rollout aborted and the previous ReplicaSet was restored, automatically, before the next wave began. The broken-template incident could not recur: it would have blanked one small region for ninety seconds, failed the analysis, and rolled itself back while the engineer who merged it was still reading Slack.

![Figure 24.2: A rollout in waves with analysis. One region, then two, then the other six, with a ten-minute analysis of error rate and p99 against the old version at each gate, and an automatic rollback if a gate fails.](figures/fig-24-2.svg)


That is the real meaning of continuous deployment at scale. Not "deploy everywhere instantly," but "deploy somewhere small, measure, and let the machine decide whether to continue." The human checkpoint moved from the deploy to the policy: we decided once what "worse" meant, and the pipeline enforced it on every release after.

#### Nine Folders Become One Template

The config repository started as nine copies of the same YAML with different numbers in it: `frankfurt/storefront.yaml`, `ohio/storefront.yaml`, and so on. Within weeks the copies drifted; a resource limit raised in Frankfurt during an incident never made it to the other eight, and nobody knew until Ohio hit the same incident.

The fix was to stop writing nine files. One **Helm chart** (or a Kustomize base; both work) described the storefront once, and a small **values file per region** carried only what actually differed: replica count, the regional Redis address, the regional database host, the cluster's ingress hostname. An Argo CD **ApplicationSet** then generated the nine Applications from a list of regions, so adding a tenth region was adding one entry to a list and one values file. The repository shrank by 90 percent and, more importantly, a change to the chart was a change to all nine, with the per-region differences kept deliberately small and visible in one place.

#### Self-Heal, and the 3 AM Fix That Vanished

Argo CD has two options that sound like features and behave like a philosophy. **Self-heal** reverts any change made to the cluster that is not in Git. **Prune** deletes any resource in the cluster that Git no longer mentions. With both on, Git is not merely the source of truth; it is the only way anything happens.

The first time that bit us, an engineer fixed a production issue at 3 AM the old way, `kubectl edit deployment` to bump a memory limit, went back to sleep, and Argo CD reverted it within three minutes, because Git still said the old limit. The Pods went back to being OOMKilled. He fixed it again. Argo reverted it again. The lesson was unpleasant and correct: in a GitOps system, **the only emergency fix is a commit**. We made that fast: a one-line change in the values file, a PR with an `emergency` label that skipped the usual review and triggered an immediate sync, and a rule that the review happened the next morning instead. The muscle memory of `kubectl edit` took months to lose, and self-heal is the reason it was lost at all.

#### Secrets, Migrations and the Runners

Three practical problems every GitOps setup meets:

- **Secrets cannot go in Git in plain text**, and GitOps wants everything in Git. We used **Sealed Secrets**: the secret is encrypted on a developer's machine with the cluster's public key, the encrypted blob is committed, and only the controller inside the cluster can decrypt it. Git holds ciphertext, the cluster holds the key, and a leaked repository leaks nothing. (External Secrets, which fetches from a vault at sync time, is the other standard answer.)
- **Database migrations have to run before the new code and after the old code stops needing the old schema**, with all of Chapter 6's expand-and-contract rules. In the pipeline this became a Kubernetes **Job** in an earlier sync wave than the Deployment: Argo ran the migration, waited for it to succeed, and only then rolled the Pods. A failed migration stopped the rollout with the old code still serving.
- **CI runners followed us out of the cloud.** GitHub Actions' hosted runners build images on GitHub's machines, which was fine until we had our own bare metal with far more CPU sitting idle. **Self-hosted runners** on our own hardware cut the image build from eight minutes to two, kept the Docker layer cache warm between builds, and pushed to a registry in the same rack. The pipeline that had been a cloud service became a workload like any other, running on the machines Chapter 20 paid for.

The numbers at the end of it: a merge to `main` produced a tested image in about two minutes; the config PR was opened automatically; a human approved it, usually within the hour, in a few seconds of reading; and from that approval, wave one was live in two minutes, the full world in about twenty-five, with the rollout having measured itself three times along the way. Nobody typed `kubectl` on a Thursday afternoon any more, and the Singapore outage that started this chapter became a story we tell new engineers to explain why.

## Chapter 24: Key Takeaways

- **CI produces one immutable artifact per commit: a tested image tagged with the git SHA. CD is the process of moving that tag through environments; nothing is ever rebuilt on the way.**
- **GitOps means the cluster pulls its state from Git and an agent reconciles the difference. Nobody pushes with kubectl, so every change has an author, a diff, a review and a revert.**
- **Never sync all regions at once. Roll in waves (smallest region first), run an automated analysis of error rate and p99 against the old version for ten minutes, and abort and roll back on failure without a human.**
- **One chart plus one small values file per region, generated by an ApplicationSet. Nine copies of a YAML file will drift within weeks.**
- **Turn on self-heal and prune. The only emergency fix in a GitOps system is a commit, so make the emergency commit path fast and review it afterwards.**
- **Encrypt secrets before they reach Git (Sealed Secrets or External Secrets). A leaked config repository must leak nothing.**
- **Run migrations as a Job in an earlier sync wave than the Deployment, with Chapter 6's backward-compatibility rules, so a failed migration halts the rollout with old code still serving.**
- **Self-hosted CI runners on your own hardware keep the layer cache warm and the registry local; our build went from eight minutes to two.**

## Chapter 25: The Grand Finale: A Live Failover

The story of Dukaan was no longer a secret. After the Scaler podcast, our engineering culture and my personal journey were out in the open. But it was our next move - the public announcement of our migration to bare metal and the almost unbelievable 95% cost savings - that truly set the Indian tech community ablaze.

The reaction was a mix of awe, disbelief, and outright skepticism. Blog posts were written, and Twitter threads debated our sanity. "It's impossible to save that much." "Their reliability must be terrible." "It's a great story, but it can't be real."

We had told the world we had built a better, cheaper, and faster engine. Now, the world wanted to look under the hood.

This is the story of the day we didn't just open the hood; we took a sledgehammer to the engine, live on camera, to prove how fast it could repair itself.

### The Challenge - "Asli Engineering"

Amidst the buzz and debate, an email arrived from Arpit Bhayani. Arpit is an ex-Googler and the creator of "Asli Engineering," a tech YouTube channel deeply respected by the best engineers in the country. His brand wasn't about high-level founder stories; it was about getting your hands dirty, diving into the code, and exploring technology from first principles. "Asli Engineering" translates to "Real Engineering," and it was a direct challenge to the often superficial, buzzword-driven conversations in the tech world.

An invitation from Arpit was different. It wasn't a friendly chat; it was a public technical audit. He wanted to talk about our move to bare metal, and I knew he would dig deep into the "how" and "why."

This time, something in me was different. The impostor syndrome that had haunted me before the Scaler podcast was gone. That experience had taught me a valuable lesson: the community didn't care about my degree; they cared about the problems I had solved.

My feeling wasn't fear; it was a fierce sense of pride in what our team had built and a frustration with the skepticism. I knew we had built something special, something that went against the common "cloud-only" dogma. I also knew that talk is cheap. I could spend an hour *telling* Arpit our system was resilient, but it wouldn't be enough to convince the doubters.

I needed to do something more. I needed to *show* them.

As we were planning the podcast, I had an idea - an idea that was equal parts brilliant and insane. I decided to pitch it to Arpit on our prep call.

"Arpit," I began, trying to sound casual, "the conversation about bare metal and cost is great. But anyone can show a cost-saving chart. I want to show them why we're so confident in this setup. I want to show them the resilience."

"What do you have in mind?" he asked.

"Let's do a live failover," I said. "While we're recording, live on air, I'll open a terminal, SSH into one of our main European production servers... and I'll shut it down completely."

There was a pause on the line. I could almost hear the gears turning in his head - the engineer in him calculating the immense risk, the showman in him recognizing the incredible drama.

"You're serious?" he finally said.

"One hundred percent," I replied. "I want people to see, with their own eyes, what happens. I want them to see the Anycast network re-route, the system heal itself, and the site stay online. No tricks, no edits. We do it live."

Arpit's response was pure "Asli Engineering." He didn't sound worried; he sounded thrilled. "Okay," he said, a grin evident in his voice. "Let's do it. Fatega to dekha jayega." (If it breaks, we'll see.)

The stage was set. This wasn't just going to be another podcast. It was a high-wire act without a net. A live, public stress test of our entire global architecture and, with it, the entire reputation of our engineering team. We were about to put everything on the line to prove our point.

### The Live Failover - Shutting Down Production

The first half of the podcast with Arpit was the deep dive. We had talked through our "Asli Engineering" philosophy. We had shown our CI/CD configs. We had debated the merits of bare metal versus cloud, backing it all up with our own shocking cost and performance data.

But talk is cheap.

"This all sounds incredible," Arpit said, leaning into the camera, playing the part of the skeptic. "But it's a complex system. How do you know it's as resilient as you say it is?"

I grinned. This was the moment I had been waiting for.

"That's a fair question," I replied. "So, let's not just talk about it. Let's test it. Right now. Live."

I shared my screen. The audience wasn't looking at slides anymore. They were looking at my desktop.

#### Establishing the Baseline

"Okay, first, let's look at a live store," I said, typing in the URL for buywow.in, the official site for Wow Skin Science. The page loaded instantly.

I opened the browser's developer tools and went to the Network tab. I pointed my mouse at the response headers for the main document. "See this?" I said, highlighting a custom header. "x-edge-route: bom1. That's our internal routing code. That tells us my request from here in India is being served by our bare-metal cluster in **Mumbai**. Fast and local."

"Now, let's see how it performs for the rest of the world." I opened the global latency test tool from KeyCDN. I typed in the URL and hit "Test." A world map appeared, and within seconds, the results started populating.

- Frankfurt: **41ms**
- London: **18ms**
- Bangalore: **22ms**
- New York: **34ms**

The numbers were beautiful. They were the physical proof of our 100ms promise.

![Figure 25.1: Live failover test, screenshot 1](images/live-failover-1.png)


![Figure 25.2: Live failover test, screenshot 2](images/live-failover-2.jpg)


![Figure 25.3: Live failover test, screenshot 3](images/live-failover-3.jpg)


![Figure 25.4: Live failover test, screenshot 4](images/live-failover-4.jpg)


#### Proving the Edge

"This," I explained, "is only possible because we are serving the site from the edge. If we were serving all of this from a single location in India, the response time for London and New York would be over 200ms, guaranteed. This is the speed of light tax we talked about, and we've eliminated it."

To drive the point home, I clicked on the result for Frankfurt in the test tool. The response headers popped up. "Look. For the test from Germany, the x-edge-route is ams1. The request was automatically served from our cluster in **Amsterdam**, the nearest node." The Anycast network was working perfectly. The audience could now see, with their own eyes, that our claims were real.

#### The Point of No Return

I took a deep breath. "Now for the fun part," I said. "Let's break something."

I switched to my terminal. The black screen with green text filled the stream. "I am now going to SSH into our live, production Kubernetes node in our **New York** data center." The audience watched as I typed ssh root@ny-prod-01 and the login prompt appeared.

"This machine is live," I narrated. "It's serving traffic right now for a portion of our users on the US East Coast." I ran htop to show the running processes - the live containers doing their work.

Then, I moved my cursor to a new line. The tension was palpable. Arpit was leaning in, watching my screen with a look of pure, nerdy excitement.

"Okay," I said. "Let's shut it down."

I typed the command, slowly, deliberately:

```
sudo shutdown -h now
```

I hovered my finger over the Enter key for a beat, letting the gravity of the moment sink in. Then I pressed it.

My SSH session instantly died. The connection was lost. The server in New York was going offline.

#### The Magic

Without missing a beat, I switched back to the KeyCDN tool. "Okay, the New York server is dead. Let's re-run the test." I clicked the button.

The results started coming in again. London, fast. Frankfurt, fast. Singapore, fast. Then the result for New York appeared. The status was still a green **200 OK**. The site was still online.

But the TTFB had changed dramatically. It was no longer a snappy 34ms. It was now **231ms**.

I clicked on the result to show the headers. "And here is the magic," I said, pointing to the screen. "Look at the x-edge-route. It's no longer New York. It now says la. Our Anycast network detected that the New York node was down and, in seconds, automatically re-routed all of our East Coast traffic to the next nearest healthy location: **Los Angeles**."

I turned back to the camera. "The latency is higher, yes, because the physical distance for the user is now greater. But the site never went down. **Not one request failed. An automatic failover, in seconds, with nobody touching anything.**"

#### What Actually Happened in Those Seconds

The demo looked like magic, and I owe the reader the mechanism, because the mechanism is the whole book.

When `shutdown -h now` ran, the first thing to die on that machine was not Kubernetes. It was **BIRD**, the routing daemon from Chapter 20, which had been holding a BGP session with the data center's router and announcing our prefix: *Dukaan's addresses live here.* The moment the session dropped, the router did what BGP routers do when a neighbour disappears: it **withdrew** the route and told its neighbours, who told theirs. Within a few seconds, every router on the US East Coast that had been sending our traffic to New York had forgotten that New York existed and fell back to the next-best path it already knew, which, by the internet's own shortest-path arithmetic, was our announcement from Los Angeles. Nobody at Dukaan made that decision. No health check of ours fired. No DNS record changed, which matters, because DNS changes take minutes to hours to propagate and this took seconds. The internet routed around the damage because we had made our address part of the internet's own map, which was the entire point of Chapters 17 and 20.

![Figure 25.5: The failover, second by second. BIRD dies with the machine, the router withdraws the prefix, the withdrawal propagates, and East Coast traffic settles on Los Angeles while New York's request rate falls to zero.](figures/fig-25-1.svg)


The 231 milliseconds was the honest cost. New York to a user on the East Coast is a short trip; Los Angeles is 4,000 kilometres further, about 40 milliseconds of extra round trip, times the handful of round trips a page needs. Slower, and still faster than the same page from Singapore on Shopify.

And now the honest footnote to "not one request failed." The handful of connections that were **in flight** to the New York machine at the instant it died did not survive; a TCP connection to a server that has been powered off is reset, and the browser on the other end would have retried. What the audience saw was that the **next** request, and every request after it, succeeded, and that the window between the two was a few seconds. That is what failover means in practice. There is no such thing as zero; there is the size of the window, and ours was the time it took BGP to converge.

#### What We Checked Before Pressing Enter

The demo was live and unrehearsed in the sense that nothing was edited. It was not reckless, and the difference between the two is a checklist I would want any engineer planning a public failure to have.

- **New York was not the only node for its users.** Los Angeles was announcing the same prefix, had been for months, and had capacity to spare: Chapter 14's three-times headroom rule, which exists for exactly this.
- **New York held no state that mattered.** It ran storefront Pods, a regional Redis and a regional catalog copy, all of which Chapter 16 made rebuildable from Kafka. No primary database, no Kafka broker, nothing whose loss could lose an order.
- **We could turn it back on.** The machine had out-of-band management, the remote power switch every bare-metal provider gives you, and I had tested it the day before. If the failover had not happened, the worst case was a few minutes of slow pages for the East Coast, not an outage.
- **It was 2 AM in New York.** The demo was recorded at a time when the node we killed was carrying its lowest traffic of the day. Confidence is good; stacking the deck is better.

We had also done this before, without a camera. Every quarter we picked a region and killed it during working hours, on purpose, with the team watching the dashboards, and wrote down what broke. The first of those **game days** found that the regional Kafka consumer did not resume cleanly after the region came back and had to be restarted by hand; the second found a dashboard that still pointed at a dead node's IP. By the time Arpit asked his question, we had killed New York three times in private. The live demo was the fourth. That is the unglamorous truth behind "fatega to dekha jayega": it was a statement of confidence because we had already seen it break, and fixed what broke.

Arpit's reaction was epic. He was speechless for a second, then just broke into a huge grin, shaking his head in disbelief. "That is insane," he said. "You actually just did that. You shut down a production server, live, and it just... worked. That is 'Asli Engineering'."

### The Echo

The live demo was the ultimate mic drop. In that one moment, we had moved from making claims to providing undeniable proof. The high-wire act was over, and we had landed it perfectly.

Arpit's stunned, excited reaction was the first wave, but the real impact came in the days and weeks that followed, in the form of an incredible outpouring from the engineering community. The YouTube comments section became a testament to what we had accomplished. It was the echo of our work, and it was louder than we could have ever imagined.

#### "This Is Insane!"

The reaction wasn't just positive; it was electric. People were not just impressed by the technology, but by the audacity and transparency of the demo itself.

The live shutdown became the stuff of legend. The comments section was filled with people in disbelief:

- **"he literally shutdown the actual server for the demo. I learnt, do not over design the architecture, just see the data and build."**
- **"this is so good that I have come number of times to see this.. especially the portion where he just shuts down the server"**

They saw the confidence it took to perform such a risky act live. One commenter, @x87-64, wrote, **"Man he is knowledgeable and confident enough to show the inside workings of his company. Really respect him."** This was the core of it. We weren't hiding behind marketing slides; we were showing our real, working, and sometimes messy infrastructure to the world. And the community respected that. As another viewer put it, **"How many CTO / Founder share so much of internal working code on YouTube... He knows that sharing helps people to learn."**

#### The "Asli Engineering" Philosophy

Our message of simplicity, first-principles thinking, and challenging the cloud-first dogma had found its tribe. The comments celebrated this mindset:

- **"This is truly 'Asli Engineering'."**
- **"Subhash bhai is Asli Engineer, forget about system design jargons.. he is living system design."**
- **"Such a great example of thinking from first principles!"**

The podcast became more than just an interview; it was a rallying cry for a different way of building. The engagement was off the charts. People who intended to watch for a few minutes found themselves captivated. As one viewer, `@_Yash_Agarwal`, wrote in a comment that touched our whole team: **"Man this video is insane... I've literally been doing engineering for last few years but it was all about writing code... but no one ever talks about these optimisations from the perspective of costs... Ive never commented on any youtube video before, creating a channel just to comment on this one."**

#### The Final Validation

This was the culmination of our entire journey. We had gone from a single, crashing 512MB server that woke me up with terror in the middle of the night, to a global, self-healing network that I could confidently try to break on a live stream without even flinching.

That confidence wasn't arrogance. It was a deep, earned trust.

- Trust in the **architecture** we had designed.
- Trust in the **automation** we had built with our CI/CD pipeline.
- Trust in the **observability** that gave us a real-time view into the health of our system.
- And most importantly, trust in the **team** that had built and maintained it all.

We weren't afraid of a server failing because we had architected for failure. We had embraced the philosophy of **"Fatega to dekha jayega"**, not as a reckless gamble, but as a statement of confidence in our ability to recover instantly and automatically.

The podcast was the ultimate proof. We had not just mastered the machine; we had demonstrated that mastery to the world.

## Chapter 25: Key Takeaways

- **Anycast failover is BGP route withdrawal: the routing daemon dies, the router drops the announcement, and the internet converges on the next-best path in seconds. No DNS change, no health check of yours, no human.**
- **Failover is never zero. In-flight connections to a dead machine are reset; the measure that matters is the window until the next request succeeds, and ours was the BGP convergence time.**
- **Only kill what is stateless and rebuildable. A node that holds a primary database or a Kafka broker is not a demo; it is an incident.**
- **Before breaking production in public: confirm a neighbour announces the same prefix with headroom, confirm out-of-band power control works, and pick the hour of lowest traffic.**
- **Run game days. Kill a region on purpose every quarter with the team watching, and fix what breaks. Confidence in a live failover is earned in private ones.**

## Chapter 26: The Accidental CTO

You have just read the story of a system. Of servers, code, and global networks. It's a story of how an engine was built, piece by painful piece.

But every engine has a ghost in the machine - a driver with a story of their own. This is that story.

It is not the polished tale of an IIT prodigy destined for greatness. It is the messy, improbable, and often desperate journey of how a commerce student from a small village in Bihar, with no degree and no connections, was thrown into the fire and somehow emerged as the CTO of a global technology company.

This is the story of the accident.

### The Crossroads in the City of Dreams

#### A Commerce Kid in a Coder's World

My story begins in a place far from the gleaming towers of India's tech hubs - a small, dusty village in Bihar. My world was shaped by two defining events: losing my father when I was just three, and being raised by the unwavering strength of my mother, a tailor who stitched together a life for us, thread by thread. Her singular dream was that I would escape our circumstances, that I would become a graduate.

But dreams cost money. After my 10+2 in the commerce stream, I found myself in Mumbai, the city that promises everything, with the goal of becoming a Chartered Accountant. The city's gravity was immense, but so was the cost of survival. The dream of a CA degree dissolved under the harsh reality of financial pressure. My mother's dream would have to wait. I had to get a job.

After a six-month crash course in computer hardware, paid for by an uncle, I landed a position at a company called Zenith Infotech. I was seventeen; the paperwork had to wait until I turned eighteen. The job was the night shift, seven in the evening to three in the morning, on chat support for American IT companies whose servers we monitored from Mumbai. You read the short version of this in Chapter 1. I remember walking in on my first day, a knot of anxiety in my stomach. The office was a sea of engineers. They moved with a confidence I couldn't comprehend, speaking a fluent, coded language of Java, C++, and database schemas. They all had computer science degrees, a badge of honor I did not possess. I was a commerce kid who knew how to fix a printer. The feeling was overwhelming: I was an outsider, an impostor.

That first day, I understood a truth that would define the next decade of my life: in this world, you either **learn, or you become irrelevant.**

#### The Vow in the Virar Local

The decision wasn't made in a moment of quiet reflection. It was forged in the crucible of the Mumbai local trains. My daily journey was a four-hour odyssey of survival - a crush of bodies and noise, traveling from the distant suburb of Virar to my office in Andheri and back. The train was a great equalizer; it didn't care about your degree. It only cared about your will to push through.

It was in that daily struggle, squeezed between a thousand other dreamers, that I made a vow to myself. I would not just survive; I would outwork everyone. I would learn the language of the engineers until I was more fluent than they were.

My life became a punishing, relentless schedule.

- **Eight hours** on the night shift, seven in the evening to three in the morning.
- **Four hours** in the Virar local.
- Every remaining waking hour of self-study at a second-hand computer on the dining table.

For **five years**, this was my life. No weekends, no holidays, no social life. While others were out with friends, I was at home with my computer, devouring tutorials on WordPress, then peeling it back to understand PHP, and then going deeper to master MySQL. In a single month at the end of 2010 I sat for five certifications, Red Hat, Cisco, Microsoft and VMware among them, because I wanted a piece of paper that said the commerce kid knew what he knew.

I was blessed with a manager, Imran Syed, who saw this hunger. He didn't see a commerce student; he saw someone willing to learn. He threw me a lifeline. When I asked him, "Bhaiya, can I build the intranet for you?", he said yes. An engineer at eight thousand rupees a month is an easy yes, but it was a test all the same. I poured everything I had learned into it, and I delivered. He pushed me again. "Now, build the partner portal." I delivered again. He encouraged me, giving me real projects to test my growing skills. He was the first person in my professional life who truly believed in me.

I was no longer the outsider. Through sheer, brute-force effort, I had earned my place.

### The Catalyst and the Escape

#### The Axe Falls

Five years of hard work had paid off. My salary had tripled in the first year alone. I had climbed the ladder from trainee to technical lead for the cloud services business, and I was now responsible for a team of 40. I had a stable job, a good salary, and the respect of my peers.

And then, the layoff hit.

The recession had reached us, there had been losses, and the decision was made in a boardroom thousands of miles away. I was called into a meeting and given the impossible task: I had to let go of my entire team. I had to walk out and tell 40 people, people I had mentored and worked alongside for years, that their jobs were gone.

I will never forget the look in their eyes. Confusion, betrayal, fear. These were people who had joined with me, who had started families, who had home loans and children starting school. They were support engineers on a proprietary system, which meant that outside that building their skills were worth very little, and they knew it. In a single moment, they were cast aside. As I watched them pack their desks, a profound and cynical thought struck me. After all their dedication, they had absolutely no control over their own lives. Their fate was in the hands of a spreadsheet.

That was the moment the entrepreneur inside me was born. I walked out of that room and a rebellious thought took over my mind: **"Kya point hi sala job ka?"** (What's the damn point of a job?). **"Khud ka kuch karenge."** (I'll do something of my own).

It was not a movie. I could not resign the next morning in solidarity. There was a house on EMI and people who ate because of that salary. Whatever I built, I would have to build it on the side, in the hours I had once spent learning PHP.

#### The Million-Rupee Blog

I didn't have a grand business plan. I just went back to what I knew: my skills and the internet. My very first blog, in 2011, was about a godman who was in the news every day; it made my first hundred dollars and died the week he was arrested. Lesson learned: build on something you actually know. So I started a technical blog, and my first article was on a problem I had solved a hundred times on the night shift: how to create a free FTP account. It ranked.

A few weeks later, an email landed in my inbox. It was from a company I had never heard of. They said they liked my blog and wanted to place their affiliate link in my article. "I had no idea what 'affiliate' even meant," but they offered me **$5 for every referral** who signed up. It sounded too good to be true, but I had nothing to lose. I said yes.

A month later, I logged into their dashboard, my heart pounding with curiosity. My eyes widened. It showed **200 referrals**. I did the math. **$1,000**.

A switch flipped in my brain. One thousand dollars. My salary at the time was around seventeen thousand rupees a month. This was three times that, and it had happened while I was sleeping.

I didn't just see a one-time payment; I saw a machine. A machine that I could build, control, and scale. I became obsessed. I dove into the world of affiliate marketing, learning everything I could. I didn't just have one blog anymore; I built dozens, targeting different products and keywords.

It was not instant. Learning SEO properly took six to nine months of effort with almost nothing to show for it, the kind of stretch where most people quit. Then it clicked. By 2013 my little blog empire was generating over **$10,000 a month**, six or seven lakh rupees, which was more than my yearly salary. That year I put in my papers at Zenith. I had found my escape from the corporate world. I was free. But I was still just a one-man army. My quest to build something truly massive was just about to begin.

### Suumit Shah

I had achieved a level of financial freedom I could never have imagined in my village in Bihar, and I had no idea what to do with it. I did not know brands. I had grown up in fifty-rupee jeans from the weekly market, and I was not about to start buying watches. So my one indulgence was this: at the end of every month I took a screenshot of my ClickBank or AdSense dashboard and posted it on Facebook. Not to sell anything. Just because a boy from Bihar had made six lakh rupees that month from a dining table in Virar, and somebody had to see it.

I was also a one-man army, and I was hitting the limits of what one person can do. So I did what I had done at Zenith: I built software to replace myself. Scripts to create blogs, scripts to manage them, scripts to watch what Google was doing to them. Soon I was not running a dozen sites. I was the commander of an automated army of **1,500 blogs**. It was a real system, with real traffic and real money, built entirely by a self-taught engineer working alone at home for a year.

Working alone at home for a year is also not as much fun as it sounds.

#### The "Hello" Message

The message request came in 2014. *Hello sir. Can we meet?*

I ignored it. People messaged me all the time after those screenshots. This one messaged again. And again. He was persistent in a way that was hard to be annoyed by, and his questions were not the usual "how do I make money online." They were sharp. He had clearly done the reading.

His name was **Suumit Shah**, and his story, when I finally heard it, ran parallel to mine. He had been an engineer at a large MNC. On his first day they sat him down with an Excel sheet of twenty phone numbers and told him to call each one and ask for a pending payment. He did it for three days. On the fourth he said, "This is not what I signed up for," and left. He built his first website for a shopkeeper in his village and was paid ten or twelve thousand rupees for a week of work, a third of his monthly salary, and he never went back to a job. Then he found the same thing I had found, affiliate marketing, and ranked a coupons site for a web host so well that a senior person at that company bought the site from him for a sum that, for a boy just out of college, was life-changing.

We finally met at a Google event in Mumbai. I was the detached one; I had been living inside a dashboard for a year. He was the opposite. He was sitting in the middle of the Indian startup scene, which at that moment was Powai and the companies spilling out of it, Housing and TinyOwl and the rest, and he talked about founders the way other people talk about cricketers. Within an hour he had made me a proposal.

"Let's start a company together. We'll make fifty lakhs in the first month."

I thought he was out of his mind. Fifty lakhs in a month was more than a lot of companies made in a year. But I was working alone from home, the only view I had was out of a window in Virar, and there was no harm in trying.

So I moved. Out of Virar, two hours and a thousand elbows from anything, into a rented place near where he lived. We took a 300-square-foot office. And in the first month, the company made **fifty-four lakhs**.

I remember looking at the number and thinking: everything this guy says is true.

#### From Agency to Powerhouse

We were a digital growth agency, and we were good at exactly one thing: making the internet send people to you for free. The first client was Housing.com. Then TinyOwl. Then the list stopped being startups and started being the brands on the hoardings: McDonald's, Sony, Viacom18, a Fortune 500 or three. Three months after we started, we moved from the 300 square feet to 3,000, near the airport, at three lakhs a month in rent, and spent twenty-two lakhs on the interiors. We hired what we called ninjas, about forty of them, growth people and engineers, and the systems we built for our clients were sending them **thirty million organic visitors a month**. Thirty million people, every month, walking into our clients' stores because of something we had done. For free.

This was our real-world MBA. From the inside, we watched hundreds of internet businesses succeed and fail, and we learned the patterns.

We also learned the problem with a service business, which is that the service is you. Every large client wanted to sit across a table from Suumit or me. Mumbai being Mumbai, that meant two hours of travel for a one-hour meeting to explain something that a dashboard could have explained in sixty seconds. So we asked ourselves the question that had been running my life since the night shift: what do we build so that we do not have to be in the room?

The answer was **Rankz**, a software product that did for anyone what our team had been doing by hand, built with my friends Kaustub and Anurag Meena. Within about six months of launch it had done a million dollars in revenue, and for the first time in my life I had money arriving while nobody, not even me, was in a meeting.

We had a great team, a profitable agency, a real product, and a reputation. The stage was set for our next act. We just did not know that the catalyst would be a global crisis that would shut the whole country's shutters at once.

### The Dukaan Revolution

Fast forward to 2020.

The COVID-19 pandemic brought India to a standstill. For the small shopkeepers, the kirana store owners and the millions of small merchants who are the lifeblood of this country, it was an apocalypse. Shops closed, customers locked in, daily earnings gone overnight. The only businesses that could do anything about it were the large marketplaces and the grocery startups with billion-dollar budgets, and they were doing it for themselves.

Suumit comes from a shopkeeper's family, and he saw the pain as a personal one. The message that lit the fuse, the Jockey notice, the restaurants he walked into, the question "if the customer cannot go to the shop, can the shop go to the customer?", all of that is in Chapter 2, along with the forty-eight hours that followed. What Chapter 2 does not have room for is what the next few months felt like from the inside.

The link went into our own communities first, the groups we had built over the agency years. Then the stores told their friends. Within a short time there were seven or eight thousand stores and orders flowing, and we knew. We dropped everything else and started posting, and posting, and posting. Within a month, a million stores. Over the lockdown, **5.6 million** small business owners used Dukaan. In the first two months alone they took over 600,000 orders and did over **Rs 100 crore** in sales, on a product that two people had built in a weekend and that had not yet raised a rupee.

The stories were the point. A grocery store in a tier-3 town serving its whole neighbourhood. Housewives earning their first independent income from handmade things. Small-town restaurants surviving on online orders. For months we had only seen numbers, orders per day, stores per hour. Then one day a message came in that Sagar, the restaurant near my home in Mumbai that I had ordered from for years, was now on Dukaan. That was the day the numbers got faces.

#### Three Term Sheets and a Court Date

The investors came fast, and not in the usual way. We were two or three weeks old. There were no financials to diligence, no revenue model, nothing to look at except who was building it and what we had built before. So they looked at that. One fund took the data we gave them and personally called eight or nine hundred of our sellers to ask whether the product was real. At one point we had three term sheets on the table, each with a twenty-four-hour deadline, and Suumit and I spent a night trying to believe it was happening.

It did not happen cleanly. In those same weeks another company took us to court over the name, and the hearing that would decide whether our app could keep operating under it was set for a date in the middle of our fundraise. We told every investor everything, before the notice, before diligence, and we assumed at least some of them would wait for the verdict. Matrix Partners and Lightspeed did the opposite. "You might be wondering whether we will back out if the hearing goes the other way," they said. "So here is what we will do. We will wire the money the day before." And they did. The money was in our account before the judge sat down.

That is how you learn who your investors are. Kunal Shah of CRED, Ryan Hoover of Product Hunt, the founders of Razorpay and Freecharge followed. They saw what we saw: a revolution in the making.

And so we come to the end of our story.

The entire technical journey you have just read, from that first panicked 3 AM call about a crashing 512MB server to a global edge network that could withstand the Shark Tank effect, was the unplanned, unscripted, trial-and-error process of trying to keep up with that explosive growth.

I started this journey as a commerce student with no degree, no experience and a mountain of self-doubt. I was thrown into the deep end and forced to learn how to build a global product, not from a textbook, but by reading the logs when things broke at 3 AM. I am the accidental CTO.

If this book has a final message, it is this: you do not need a perfect resume or a degree from a fancy college to build something meaningful. All you need is a problem that you care about so deeply that it keeps you up at night, and a relentless, burning curiosity to learn what it takes to solve it. The question that has run my entire life is the one I asked under the fourth desk at Zenith and still ask every night: *what do I learn now?*

Our mission is to help the next 70 million merchants in India go truly digital, and the support from our investors, and most importantly our incredible team of ninjas who pull this off every day, will help us get there.

And to think, it all started with a "hello sir" that I ignored.

## Chapter 26: Key Takeaways

- **Skills tied to one employer's proprietary system are worth very little outside its building. Forty support engineers learned that in a single afternoon; learn the things that travel.**
- **Build the side business while the salary still pays the EMI. The blogs were built in the hours once spent learning PHP, and the resignation came only after they out-earned the job.**
- **Build on a subject you actually know. The godman blog died the week he was arrested; the free-FTP article, drawn from a hundred night-shift tickets, ranked and started everything.**
- **Expect six to nine months of effort with nothing to show before a new skill pays. Most people quit inside that window; the ones who do not get the $10,000 months.**
- **When you are the bottleneck, write software to replace yourself: one person ran 1,500 blogs, and later a 300-square-foot agency became Rankz, a product that earned while nobody was in a meeting.**
- **A service business sells your presence in the room; a product sells your absence. Ask which one you are building before you hire forty ninjas.**
- **Investors who wire the money the day before a court hearing are showing you who they are. Tell them everything first, before the notice and before diligence; it is also how you find out.**
- **The question that built the system is the one to keep asking every night: what do I learn now?**

# Acknowledgments

This book has my name on the cover, but the story it tells was not written by me alone. It was written in the late-night code commits, the passionate Slack debates, the frantic war-room calls, and the shared victories of an incredible team of builders, dreamers, and ninjas. I may have been the conductor, but they were the orchestra.

The entire Dukaan team, past and present, has my deepest gratitude. While I cannot name everyone, I want to take a moment to acknowledge a few of the key individuals whose contributions were nothing short of monumental.

**Atul Dubey**, my friend and our VP of Engineering. A true architect in every sense of the word. While I was often deep in the weeds of our core infrastructure, Atul was the visionary who solved one of our most complex and critical challenges: how to allow thousands of sellers to have unique, beautiful, and high-performance themes. He created Sceptre, our very own theme engine from the ground up. It was our answer to Shopify's Liquid, a masterpiece of engineering that gave us the flexibility of a world-class platform while maintaining the ludicrous speed of our edge network. The beauty and variety of our storefronts are a direct result of his brilliance.

**Manish Nikam**, the master craftsman who took the vision of Sceptre and turned it into a full-fledged, robust reality. Manish led the team that evolved Sceptre from a concept into a powerful engine that our sellers use and love every day. He handled our entire frontend, a colossal task, with a calm, focused dedication that inspired his entire team. The seamless, beautiful experience our sellers have is a testament to his leadership and mastery.

**Anuj**, a force of nature. For the longest time, Anuj single-handedly led the development of our entire seller-side dashboard. This is the heart of our product, the command center for millions of merchants. He took on this immense responsibility with a level of ownership and skill that is incredibly rare. The simplicity and power of the Dukaan dashboard are his legacy.

**Dipen**, the architect of Optimus, the internal name for our core backend engine. If Sceptre was the beautiful face of Dukaan, Optimus was its powerful, beating heart. Dipen is a quiet giant, a first-principles thinker whose brilliant architectural decisions are the foundation upon which our platform's reliability and scalability are built.

**Shubham**, one of our core backend engineers. Not every contribution has a fancy project name, but the work of engineers like Shubham is the bedrock of the company. He was one of the key builders who laid the bricks and wired the circuits of Optimus, ensuring that the engine was not just well-designed, but also ran smoothly day in and day out.

**Nishant**, one of our earliest hires and a kick-ass engineer. Nishant is the embodiment of the Dukaan spirit. He started as a versatile builder who could jump on any problem, but as the company grew, he grew with it. He took complete ownership of our logistics services, one of the most complex parts of our business, and built it end-to-end, a true leader in the making. (And yes, a formidable foosball player).

**Mir**, our product designer. Technology without great design is just a machine with no soul. Mir gave Dukaan its soul. He has an incredible empathy for our users and a talent for turning complex workflows into simple, beautiful, and intuitive interfaces. He made our powerful technology accessible to everyone.

And then there's **Neel Shet**. Neel's story is perhaps the most unique and perfectly captures the essence of Dukaan. He started as one of our most passionate customers. He was running a restaurant on our platform and would send us paragraphs of detailed, insightful feedback every single day. His feedback was so good that we finally told him he should just come and build it himself.

I literally told him: "Bhai, here are the engineers, sit with them and build."

He joined us as an Entrepreneur in Residence and went on to lead our product efforts for a long time. But Neel didn't stop there. As a product manager, he would sometimes get frustrated with the pace of development. So, in true Dukaan fashion, he decided to solve the problem himself. He picked up coding in his spare time. Soon, he wasn't just writing product specs; he was building entire plugins and integrations on the Dukaan platform on his own. From customer to product leader to builder - Neel's journey is an inspiration and a testament to the culture we strive to create.

To these individuals, and to the hundreds of other ninjas who have poured their hearts and minds into this company, thank you. This book is the story of the systems we built together.

# A Letter to Suumit

Suumit,

This book opens with your voice on the phone at 3 AM, and it closes with you, because that is how the last twelve years have gone.

You sent the first message, *Hello sir. Can we meet?*, and I ignored it. You sent it again, and again. Everything in these pages, the servers, the edge network, the million stores, exists because one of us refused to take silence for an answer, and it was not me.

You told me we would make fifty lakhs in our first month. We made fifty-four. I stopped arguing with your numbers after that, and most of this book is me building systems fast enough to keep up with them.

People ask what a co-founder is. Mine is the name that lights up my phone at night with one word, *Urgent*, and gets "2 min" back before the second message arrives. Mine is the person who wrote to me at the end of a long day: "I know you're going through a lot and you don't say anything. So let me tell you again: whenever you need anything, call. *Paanch minute mein aa jaunga.*" I never once doubted the five minutes.

You see the whole painting before there is a canvas, and then you find the half-pixel that is out of place. You carried the vision while I was buried in the logs. You were proud of me out loud on days I could not be, and called it "the beginning of the era of thousands of Subhash." Building a company is lonely in ways our families cannot fully see. I was never alone in it.

After Dukaan came Bot9, and after Bot9 came Rollout, and it was still the two of us, still shipping at midnight. The lean years were real, and in the worst of them you apologised to me, as if any of it was yours to carry alone. My answer then is my answer now: *we are in this together. Good, bad, ugly and heaven.*

When I told you about this book, you said the last book you had read was *Five Point Someone*, and that it was the story of your life. I hope this one is the story of ours.

You once wrote to me at three in the morning, "thanks for being there always." It was always the other way around.

Thanks for being there, as always, Suumit.
