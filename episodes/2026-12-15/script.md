---
date: 2026-12-15
title: "De Wever faces the Chamber, Trump's Christmas ceasefire, and Google's Gemini agent"
summary: "Belgium's caretaker Prime Minister is summoned to parliament, Trump announces a Christmas truce at the G20 in Miami, and Google turns Gemini into an agent that can make phone calls for you."
writer: claude
---

## Intro
Good morning Thomas, it's Tuesday the fifteenth of December. In Belgium, the opposition wants caretaker Prime Minister Bart De Wever in the Chamber this afternoon, while Vooruit blows hot and cold on a restart. At the G20 in Miami, President Trump announced a Christmas ceasefire between Russia and Ukraine. And in AI, Google is turning Gemini into an agent that can phone a shop for you.

## AI
We start with AI, and with Google, which wants its assistant to stop answering questions and start running errands.

On Monday, Google launched what it calls the Gemini agent for consumers. According to TechCrunch, it lives in a new Agent tab in the Gemini app. It is one ongoing conversation that carries context forward, so you do not have to explain yourself again every time. It connects to your Gmail, Calendar and Drive. It can research products and keep an eye on them, place orders, and work through your email.

The most striking part is the phone. Google says the agent can call businesses on your behalf, using new voice models, to check whether a store has something in stock, ask for a price, or book an appointment. It can also handle requests with several steps across Gmail, Calendar, Docs, Sheets and the web, and it keeps working when your phone is locked, sending you notifications as it goes. On Android in the United States, a new connector lets it read your text messages, summarise chats and draft replies.

There is no price, and no date for Europe yet. The agent is rolling out to all users in the United States, Canada, Australia and South Korea, on phones, the web, Mac and Windows. Google says more countries will follow next year. TechCrunch also makes a fair point: with the business version launched in October, the small specialised agents called minis last week, and a feature called Tasks, it is getting hard to tell which Google agent does what.

Our second story is a very concrete build decision, and it is the kind of thing worth copying. LangChain, the company behind a popular toolkit for building AI applications, published a detailed account over the weekend of how it cut the cost of its own internal agent. That agent is called Robin. Staff send it requests in Slack, thousands a day: writing code, opening pull requests, doing research.

At first, almost everything went to Anthropic's most capable model, Claude Opus. LangChain then added a model router. That is a small, fast model that reads the first message of each conversation and decides which bigger model should handle it. The rule is simple. Open-ended requests, such as "figure out why sign-ups dipped last week", go to Opus. Well-defined requests, such as "put last week's sign-ups in a table by day", go to OpenAI's cheaper Sol model. About seventy per cent of conversations ended up on the cheaper model.

The result, according to LangChain, was that the average cost per conversation fell by forty-two per cent, from one dollar ninety-four to one dollar thirteen, with no meaningful drop in completed tasks or merged code. One honest detail: in a look back at six hundred and fifty-eight conversations, Opus did produce noticeably less user friction on the open-ended requests, meaning people had to correct it less. On the well-defined ones it had no edge, at almost four times the cost. Keep in mind these are LangChain's own measurements, not an independent test.

Now to the money behind all this. In a filing with the American securities regulator on Monday, Cloudflare, the internet infrastructure company, announced a seven-year deal worth more than eight point six billion dollars with an unnamed American AI company. Most of it, seven point nine billion, is for ordinary processors, not the specialised AI chips we usually hear about. That fits the shift towards agents, which spend a lot of their time running code, browsing and calling tools rather than just generating text. Cloudflare says it will spend about two point three billion dollars on hardware to deliver it.

So why does the Gemini agent matter for a product manager? Because the user interface for many tasks is quietly moving from screens to conversations between agents and businesses. If Gemini can phone your customer service line or check your stock, then your product needs to be easy for an agent to use, not just a person. And the LangChain story is the other half of the lesson: once agents run at scale, routing each job to the cheapest model that can do it well is a product decision, measured with your own evaluations, not a detail to leave to engineering.

## Politics
Over to politics, and to Belgium, where the fallen government is still looking for a way back.

The opposition wants answers. According to Bruzz, the left-wing PVDA, Vlaams Belang, Groen and the Socialist party all filed motions to summon caretaker Prime Minister Bart De Wever to the Chamber for this afternoon's plenary session. PVDA's Raoul Hedebouw called it a political circus that must stop. The Socialists' group leader, Pierre-Yves Dermagne, told La Libre they would not settle for a video message. Vlaams Belang's main question is whether De Wever will propose dissolving parliament, which is the step needed for early elections.

That looks unlikely for now. According to Bruzz and Brussels Signal, N-VA's group leader Axel Ronse said on Sunday that his party will not back a motion to dissolve parliament. Without one, the forty-day countdown to elections does not start.

All eyes remain on Vooruit, the only coalition party that rejected the final budget proposal. In interviews with several Flemish papers on Monday, its president Conner Rousseau did not rule out a second De Wever government, but said there was no point unless the content changes. The Brussels Times reports that he wants very clear guarantees on his party's three conditions: protecting purchasing power, protecting healthcare, and a larger contribution from the very wealthy. Rousseau said nobody had contacted him about a restart, and that he only read about it in the press. He also gave his version of Friday night. According to De Standaard, De Wever told him not to panic, because he was about to propose something Rousseau would probably refuse.

The other parties see it differently. MR's president, Georges-Louis Bouchez, argued in a video that the answer is a budget as quickly as possible, and accused the opposition of already seeing themselves as ministers. But he also said, according to La Libre, that it might have been better not to resign. MR's Interior Minister, Bernard Quintin, said the scenario on the table is the continuation of this coalition. And Walloon Minister-President Adrien Dolimont asked for an urgent meeting of the concertation committee, where the federal government and the regions meet.

Staying in Brussels, but at European level. On Monday, foreign ministers reached political agreement on the European Union's twenty-second sanctions package against Russia, according to Eunews. It includes a visa ban for people who fought for Russia, more shadow-fleet tankers, a ban on crypto transactions to stop sanctions being dodged, and limits on Russian athletes. Economic sanctions will now be extended for three years at a time instead of six months. The High Representative, Kaja Kallas, said Moscow is trying to divide Europe, but Europe remains united. There was no unanimity on banning tourist visas for Russians.

European leaders meet tomorrow evening in Brussels for a short summit, after the planned two-day meeting was cancelled because of the political situation in Spain. According to Ukrinform, which cites António Costa's invitation letter, leaders are expected to reaffirm support for Ukraine and agree conclusions on more pressure on Russia. They are also set to appoint the next President of the European Central Bank. Decisions on the long-term budget and Ukraine's funding for next year still wait until January.

Now to the world, and the G20 summit in Miami, hosted by President Trump at his Doral golf resort. In his opening remarks on Monday, Trump said Russia and Ukraine had agreed to a complete ceasefire on the twenty-fourth, twenty-fifth and twenty-sixth of December, according to ABC News. That adds to truces around New Year and Orthodox Christmas that Trump announced on Friday. The Kremlin says those were Putin's own initiative. President Zelensky said over the weekend that Ukraine would support them, but ABC reports he had not commented on Monday's new dates. Ukraine was not invited to the summit. Putin addressed it by video, and according to the Kyiv Post, said Ukraine's authorities must first confirm their legitimacy before any peace treaty. Ursula von der Leyen urged him to end the war, asking, quote, "Why not today?"

Trump is due to hold a dinner with China's President Xi Jinping this evening. A senior American official told ABC it would be a stocktaking of their trade deal. The trade truce between the two countries expires on the tenth of January.

## Energy
Over to energy, and back to Belgium, where the country's biggest offshore wind tender is about to restart, government crisis or not.

Energy Minister Mathieu Bihet has announced that the tender for the first wind farm in the Princess Elisabeth zone will be relaunched next Monday, the twenty-first of December. That is according to the shipping and offshore site Splash247. The zone lies about forty-five kilometres off the coast, and will connect through the energy island that Elia is building. This first site is for up to seven hundred megawatts. The earlier tender was suspended over state aid rules, grid reinforcement and the island's construction timetable.

The new rules matter. The winner gets a two-way contract for difference, which I will explain in the term of the day, and the lowest price wins. Builders now get five years instead of four. Under the European Union's Net-Zero Industry Act, at least seventy-five per cent of the turbines must not come from China or be assembled there. The European Commission approved the support scheme in November, and results are expected in late twenty twenty-seven. The industry group Belgian Offshore Platform welcomed the relaunch, but wants clarity on future grid tariffs, warning that uncertainty pushes up the prices developers bid.

The other big Belgian file, nuclear, is now firmly on hold. World Nuclear News sums up where things stand after the government's fall. The letter of intent between the state and Engie, signed in April, covers all seven reactors at Doel and Tihange, the staff, and the costs of dismantling them. The target date for the main terms has now slipped three times, from October to November to last Saturday, and the letter stays valid until the end of June twenty twenty-seven. The joint statement spoke of significant progress, but said some disagreements remain. The ten-year life extension of Doel 4 and Tihange 3, until twenty thirty-five, rests on a separate, earlier deal.

Staying with Engie, but in France. According to Reuters, as published by Boursorama, Engie has agreed to sell thirty per cent of Storengy France, which runs underground gas storage, to the French public investment bank Caisse des Dépôts. The deal values the whole company at four point nine billion euros, and Engie says it will cut its net debt by about one point three billion euros. Engie keeps control, and the deal should close in the first half of next year.

That storage is very much in focus this winter. According to IntelliNews, Germany's gas stores were only forty-five per cent full on the twelfth of December, a record low for the date. Across the European Union, storage was under fifty-eight per cent, the lowest for this time of year since twenty eleven. A windless week made German power plants burn more gas. Even so, prices have been falling. The main European gas price, at the Dutch hub known as TTF, settled at almost seventy-five euros per megawatt-hour last Thursday, twenty-eight per cent below its late-October peak. The next test comes on the first of January, when, according to IntelliNews, the European Union's ban on long-term Russian liquefied gas contracts takes effect. The data firm Platts estimates that removes about a third of Europe's long-term supply of liquefied gas. Analysts' views on whether that will push prices up again are, for now, forecasts.

## Term of the day
Today's term is the two-way contract for difference, from the Belgian offshore wind tender.

The government and the wind farm agree a fixed price for electricity, called the strike price. The wind farm sells its power on the normal market. If the market price is lower than the strike price, the government pays the difference. If the market price is higher, the wind farm pays the difference back. That second part is why it is called two-way.

Think of it like agreeing with a friend to split a taxi at a fixed twenty euros each. If the fare comes to less, you pay your friend the gap. If it comes to more, they pay you. Either way, both of you know exactly what the ride will cost. For wind farms, that certainty makes it much cheaper to borrow money, which should mean lower prices in the bids.

## Outro
That's it for today. This afternoon we'll see whether De Wever goes to the Chamber, and tomorrow European leaders meet on Ukraine. Thanks for listening, Thomas, and have a good Tuesday.
