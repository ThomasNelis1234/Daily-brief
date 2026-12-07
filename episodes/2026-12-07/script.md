---
date: 2026-12-07
title: "Belgium's budget conclave begins, Alibaba's laptop-sized Qwen4, and Europe's cold, windless week"
summary: "The coalition locks itself in to find ten billion euros, Alibaba releases an open model that runs on a laptop, and Europe burns through its gas as the wind drops."
writer: claude
---

## Intro
Good morning Thomas, it's Monday the seventh of December, and this is your Daily Brief. Today, Belgium's five coalition parties go into a budget conclave this afternoon, with the government's survival on the line. Alibaba has released a capable open model small enough to run on a laptop. And Europe is draining its gas storage at the fastest pace in a decade, as cold, still weather keeps power prices high.

## AI
We start with AI, and with a model that is interesting less for how big it is than for how small it can get.

On Friday, Alibaba released Qwen4 thirty-five B A three B. It is the first open-weight model in its fourth-generation Qwen family. Open-weight means anyone can download the model itself and run it on their own hardware, instead of only renting it through an online service. It is published under the Apache licence, one of the most permissive there is, so companies can use it commercially and change it as they like.

According to VentureBeat, the model reads text, images and video, and it can take in about a million tokens at once. That is roughly the size of a large codebase or several books. It uses the mixture of experts design we have discussed before: of its thirty-five billion core parameters, only about three billion are active for each word it writes. The rest sit idle until a question calls for them. That is what keeps it fast and cheap.

The headline claim is about size. VentureBeat reports that compressed versions need roughly eighteen to twenty-five gigabytes of memory. That means they fit on a MacBook with twenty-four gigabytes, or a Windows laptop with thirty-two. Alibaba says the model beats its previous mid-sized dense model and matches a much larger sibling at about a third of the size. On the Artificial Analysis intelligence index, an independent benchmark that combines many tests, it scores twenty-five. The larger sibling scores twenty-eight. VentureBeat puts the cost of running one benchmark task at fifty-five cents, against about three and a half dollars for the older model. Through Alibaba's own cloud, it costs six cents per million input tokens and thirty-six cents per million output tokens.

There are caveats. VentureBeat notes the model is wordy: it ranked last of sixteen models in its size class on how much text it produces to reach an answer. Longer answers mean slower responses and higher bills, which eats into the price advantage. And on one hard reasoning test, its score actually fell compared with the previous generation.

So what does this mean for a product manager? For a growing set of tasks, the choice is no longer simply which cloud model to rent. A model that runs on a laptop or a single company server changes the trade-offs on privacy, cost and latency. Customer data never has to leave the building. There is no per-call bill. And it keeps working without a network. The sensible approach is to treat model choice like any other build-or-buy decision: test the small open model on your real tasks, measure quality and answer length, and only pay for a frontier model where the difference shows.

Staying with how AI products are built, Meta has published an unusually detailed look at its advertising engine. In a post on its engineering blog on Friday, Meta describes a system it calls Long Memory Search. The problem is simple to state. To decide which ad to show you, Meta's models look at your past activity. But history keeps growing, and processing all of it gets expensive fast. So the default was to keep only the most recent events and throw the rest away, even when older behaviour was more relevant.

Meta's answer borrows from retrieval-augmented generation, the technique where a chatbot looks up relevant documents before answering. Here, your engagement history is treated like a library, and each ad request is a search query. The system fetches a small, varied set of relevant past signals, chunked by week, and passes those to the ranking model. Meta describes it as treating history scaling as a retrieval problem. It reports a one per cent lift in clicks on Facebook Feed and Reels, a one point two per cent lift in conversions, and five to ten times better compute efficiency than simply feeding in more history. One per cent sounds small, but at Meta's scale it is a great deal of money. The lesson travels well beyond ads: when context gets too big, search it rather than stuffing it all in.

Finally, a quick note on where models are sold. According to Implicator, a newsletter that tracks model releases, Amazon made the Chinese lab Z dot A I's model GLM five point four generally available on its Bedrock service on Friday. Earlier in the week, Mistral began hosting the same model on its European endpoints. It is another sign that the big platforms increasingly compete on distribution, letting customers mix models from many labs, rather than only pushing their own.

## Politics
Over to politics, and to Belgium first, where the coalition is about to lock itself in.

At two o'clock this afternoon, Prime Minister Bart De Wever's five-party coalition begins a budget conclave in Brussels. A conclave is a closed-door negotiating session that is meant to run until there is a deal. According to Reuters, as reported by Brussels Morning, the Prime Minister's spokesperson confirmed the start time on Saturday, but would not say whether talks will continue non-stop until an agreement.

According to the news site twenty-one News, the five party presidents will do most of the negotiating, with advisers working behind the scenes. Participants can keep their phones, and they are not expected to sleep on site. The plan is to agree the broad lines first, then go through the measures one by one.

The task is the same as last week: an extra effort of about ten billion euros to put the federal budget back on track by twenty twenty-nine. The dividing line is how to split that between savings and new income. Vooruit wants to protect automatic wage indexation, limit savings in healthcare, and ask more of the wealthiest. The MR wants to cut public spending and opposes new taxes. Last Thursday, the MR president Georges-Louis Bouchez said that seven to eight billion euros of measures were close to consensus.

The stakes are explicit. De Wever has said that without a deal by the turn of the year, there would be no point in the government continuing. Vooruit's Conner Rousseau sounded cautious over the weekend, but said his party would give the conclave an honest chance and do everything possible to succeed. We will follow it through the week.

Now to Europe, and to the war in Ukraine, where there has been a flurry of diplomacy.

On Friday, national security advisers from Ukraine, the United States, the European Union, NATO, France, Germany, Italy, Poland and the United Kingdom issued a joint statement. They said they were ready for talks with Russia and urged Moscow to agree a date. The American envoys Steve Witkoff and Jared Kushner were among those involved.

Politico Europe, citing four European officials and reported by the Kyiv Independent, says European allies have since agreed a framework for such talks. Sanctions on Russia would be lifted step by step, in return for Russia keeping to a peace deal. The European Union is also working on a so-called snapback mechanism, which would reimpose sanctions immediately if Russia broke the terms. Working groups would cover territory, ceasefire monitoring and security guarantees. To be clear, this is a proposal. Russia has not agreed to it, and no date is set.

Moscow's first response was cool. According to Factrail, the Kremlin spokesman Dmitry Peskov said on Saturday that European governments first had to clarify their intentions, and that wider talks might be pointless. The European Union's foreign policy chief, Kaja Kallas, has her own doubts about the American side. She said Kushner had absorbed the Russian narratives, according to Politico.

Meanwhile, President Volodymyr Zelensky arrived in Britain on Sunday on an unannounced visit. The Kyiv Independent reports he promised some very important joint decisions with London, without saying what they are. Today he is expected at a parliamentary summit of the Crimea Platform in London. In an interview with the American channel Newsmax, Zelensky also urged President Trump to put more pressure on Vladimir Putin, saying a conciliatory approach has never worked.

Staying with the European Union, the clock is ticking towards the summit of the seventeenth and eighteenth of December. According to the Rio Times, leaders failed last month to agree on the long-term budget for twenty twenty-eight to twenty thirty-four, and on a forty-five billion euro loan for Ukraine. Both return to the table in ten days.

In the United States, two stories from Friday. According to Euronews, John Bolton, President Trump's former national security adviser, was sentenced to six months in prison. And Mike Waltz, who served as Trump's first national security adviser, was named White House press secretary.

And in China, Euronews reports that a fire on an expressway in Fuding, in the south-east of the country, killed twenty-six people on Friday.

## Energy
Over to energy, and to a cold, windless week that is testing Europe's system.

On Friday we told you about Belgium's highest daily power price in almost four years. That was not a one-off. Bloomberg reported on Friday that Europe's extreme power prices are set to last into this week, because wind output is expected to stay low. That is a forecast, and the weather can still turn. But the signs are clear in the market data. According to the energy consultancy Prestige Business Solutions, German day-ahead power for Friday settled at about four hundred and ninety-one euros per megawatt-hour.

Gas is where it bites hardest. When the wind drops, gas-fired power stations fill the gap, and that gas comes out of storage. According to FinScans, summarising a report from Oilprice, European Union gas storage was sixty-three per cent full last Thursday, against seventy-four per cent at the same point last year. Storage has fallen almost twelve percentage points in just over five weeks. Withdrawals have been above the five-year average every day since the twentieth of November, which FinScans calls the fastest drain in a decade.

Is that a reason to worry? The International Energy Agency's director, Fatih Birol, is quoted as saying he does not expect shortages, but that a harsh winter could push prices higher. Two things are helping. Asian demand for liquefied natural gas is weak, so Europe is winning the race for American cargoes. And the Dutch gas benchmark actually eased on Thursday, to about eighty-one euros per megawatt-hour. Remember, too, that the European Commission proposed last week to let the strict ninety per cent filling target expire. A drain this fast is exactly what critics of that proposal will point to.

Back to Belgium, where this is a decisive week for nuclear power. By Saturday, the twelfth of December, the Belgian state and Engie aim to sign heads of terms, the main outline of a deal, on the state taking over Engie's seven nuclear reactors at Doel and Tihange. That covers the plants, their staff and the costs of dismantling them. The target has already slipped twice. In November, the two sides said significant differences remained, especially on the price, according to World Nuclear News. And the deadline now coincides with the budget conclave, which leaves the government with a crowded week. Watch for either a signature or a third delay.

Finally, a Belgian startup working on one of industry's hardest problems. Late last month, ARK Capture Solutions, founded in Louvain-la-Neuve in twenty twenty-four by two former TotalEnergies engineers, raised more than five point four million euros, according to Move the Needle. The round was led by the venture arm of the steelmaker Aperam. ARK captures carbon dioxide from factory exhaust using only electricity, rather than heat from burning fuel. Its pilot at a waste incinerator in Thumaide used about four hundred and fifty kilowatt-hours of electricity per tonne of carbon dioxide captured. Next comes a mobile unit that will capture one thousand tonnes a year, moving between steel and biogas sites in Wallonia. Of course, an all-electric process is only cheap when electricity is. This week is a reminder of that.

## Term of the day
Today's term is quantisation. It came up twice today: in the compressed versions of Alibaba's new model, and in Meta's advertising system.

An AI model is essentially billions of numbers. Normally, each number is stored with a lot of precision, which takes a lot of memory. Quantisation means storing those numbers with less precision, so the whole model becomes much smaller and faster.

Think of a photo. A full-quality image file might be twenty megabytes. Save it as a compressed version and it drops to two, and on your phone screen you can barely tell the difference. Quantisation does the same to a model.

That is why Qwen4 can squeeze onto a laptop. The trade-off is a small loss in quality, so it is always worth testing the compressed version on your own tasks before relying on it.

## Outro
That's your Daily Brief for Monday. Keep an eye on the budget conclave, which starts this afternoon, and on Saturday's nuclear deadline. Stay warm, the wind may stay away a little longer. Have a good week, Thomas, and I'll be back tomorrow.
