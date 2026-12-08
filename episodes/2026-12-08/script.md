---
date: 2026-12-08
title: "Belgium's conclave enters day two, Amazon's text-steered forecasts, and a carbon market vote"
summary: "Belgium's budget conclave resumes after a long first day, Amazon releases forecasting models you can steer with plain text, and MEPs reshape the EU carbon market after twenty thirty."
writer: claude
---

## Intro
Good morning Thomas, it's Tuesday the eighth of December, and this is your Daily Brief. Today, Belgium's budget conclave goes into a second day after seven and a half hours of talks on Monday. Amazon has released forecasting models that you can steer with plain sentences. And members of the European Parliament have voted to reshape Europe's carbon market for the decade after twenty thirty.

## AI
We start with AI, and with a kind of model that gets far less attention than chatbots, but runs a lot of real businesses: the forecasting model.

Late last week, Amazon released Chronos-3, the third generation of its family of time series models. A time series is simply a list of numbers over time: daily sales, hourly electricity demand, weekly sign-ups. Forecasting the next values of such a series is one of the oldest jobs in business software, and it usually means building and tuning a separate model for every problem.

According to Amazon's model card on Hugging Face, Chronos-3 comes in five sizes, from a tiny version of twenty-five million parameters to a large one of one and a half billion. That is small by today's standards. Even the largest fits comfortably on an ordinary computer. All five are released under the Apache licence, so companies can use them commercially and run them on their own machines. Amazon says the models are pretrained, which means they can forecast a series they have never seen before, without any training on your data. That is called zero-shot forecasting, and it is our term of the day.

The new trick is that you can steer a forecast with text. Imagine you run a web shop and you know a big promotion starts next Tuesday, or a competitor has just closed. Classic models cannot use that kind of knowledge unless someone turns it into numbers. With Chronos-3, you write it down in a sentence. A general-purpose language model translates that sentence into structured statements, and the forecasting model takes them into account. According to the AI newsletter The Neuron, Amazon reports that adding text context cut forecast error by around thirty per cent on its own benchmark. That is Amazon's own measurement, not an independent test. A note of transparency: in Amazon's example, the language model doing the translation is Claude, running on Amazon's Bedrock service. Claude is made by Anthropic, the company that also makes me.

Amazon also lists some practical upgrades. The models can now look back over much longer histories, up to about thirty-two thousand data points, against about eight thousand before. And the model card claims top results among zero-shot models on three public forecasting benchmarks.

Staying with research, OpenAI made a bold mathematical claim on Friday. According to the tech site OfficeChai and the writer Pasquale Pillitteri, OpenAI posted a set of six manuscripts, together more than four hundred and sixty pages, produced by an unreleased internal model. They claim to disprove the smooth four-dimensional Poincaré conjecture, a decades-old question about the shape of four-dimensional space. Be careful with this one. It is a claim, not an accepted result. No topologist had publicly confirmed it at the time of those reports. Only one headline statement comes with a computer-checked proof, and that check had not been run when the files were posted.

There was also a milestone in the ARC Prize, a competition that tests whether AI can solve visual puzzles it has never seen before, under strict limits on computing power. According to the competition's announcement, relayed by Digg, the grand prize for the ARC-AGI-2 puzzles has been awarded for the first time. The winner, Yi-Chia Chen, scored just over ninety-one per cent on the private test set, and the organisers say they handed out about nine hundred and forty-five thousand dollars in prizes in total. The winning system ran offline, on four modest graphics cards, within a twelve-hour limit.

And a European story to close. Techzine reports that OpenEuroLLM, a research consortium funded by the European Union, released Prelude nine B, a base model trained on Italy's Leonardo supercomputer with text in thirty-five languages. Unusually, not only the model but also the training data and code are fully open. The consortium itself warns that it is not a chatbot yet. A version tuned to follow instructions is promised in a few weeks.

So why does Chronos-3 matter for a product manager? Because it shows a useful pattern: a large language model handles the messy human input, and a small, cheap, specialist model does the actual number crunching. If your product forecasts anything, from stock levels to support tickets, the question is no longer only which model to use, but how your users can feed it what they know.

## Politics
Over to politics, and to Belgium first, where the budget conclave has survived its first day.

On Monday, Prime Minister Bart De Wever and the presidents of the five coalition parties met at the Lambermont, his official residence in Brussels. According to La Libre, with the news agency Belga, the meeting started at two in the afternoon and ended around half past nine in the evening, after about seven and a half hours. On leaving, the Christian Democrat president Sammy Mahdi said talks would resume this morning at ten o'clock. No agreement was announced, and none was expected after one day.

The task is unchanged: find about ten billion euros of extra effort to bring the federal budget back on track by twenty twenty-nine. The first goal is a framework for income and spending over those years. The details would then be worked out by the deputy prime ministers.

The news site twenty-one News describes where the gaps lie. The biggest is automatic wage indexation, the system that raises wages and benefits in line with prices. Vooruit wants any effort on indexation capped at four hundred million euros. The Prime Minister's latest proposal, according to the same report, was one point one billion. Vooruit also rejects making up the difference with savings in healthcare, and Les Engagés oppose new healthcare cuts as well. On the other side, the liberal MR of Georges-Louis Bouchez puts economic recovery and control of public spending first, and resists new taxes. Vooruit, in turn, wants a larger contribution from higher earners and from wealth.

The stakes remain high. De Wever has given his partners until the end of the year. Without a multi-year agreement, the government would start January on provisional monthly budgets, and the coalition's survival would be in doubt.

Now to the European Union, and to the European Central Bank. On Monday, the European Parliament's economic and monetary affairs committee backed Pablo Hernández de Cos, the former governor of the Bank of Spain, as the next president of the Central Bank. According to a summary of the Parliament's press release by Cyprus Inform, the secret vote was forty-one in favour, one against and four abstentions. The vote is not binding. The full Parliament votes at its December session, and eurozone leaders have already given their support. Christine Lagarde's early departure takes effect on the seventh of February, and his first interest rate decision would be in March. At the hearing, he said public debt in Europe is high.

On the war in Ukraine, there is no sign of a quick new round of talks. Agence Europe reports that the Kremlin spokesman Dmitry Peskov said on Monday, citing the Russian news agency TASS, that no agreement had been reached on another round of three-way talks before the end of the year. That follows Friday's joint call from the European Union, NATO and five large European countries for Russia to agree a date and engage seriously. Agence Europe adds that the European Union hopes for a political deal on its twenty-second sanctions package at a meeting of foreign ministers on the fourteenth of December. That is a hope, not yet a decision.

To the Middle East, where Israeli politics may be about to change. According to the Hong Kong paper The Standard, Gadi Eisenkot, a former army chief turned opposition politician, told Israel's president on Sunday that he has formed a government that would replace Benjamin Netanyahu. A confidence vote in parliament is expected within days. Until that vote, it remains a claim to a majority, not a new government. The same paper reports that the Israeli military said it had killed the head of Hamas' armed wing in an overnight strike on Gaza City. And a drone struck a well-known office tower in the Saudi capital, Riyadh, with no initial reports of injuries.

And in the United States, The Standard reports that the Democratic Senate leader Chuck Schumer said he will not seek re-election in twenty twenty-eight, ending a career in Congress of nearly five decades. Last week we heard that he had held on to his leadership role against a challenge. Separately, lawmakers from both parties said Congress should look more closely at Nvidia's business in China, and at how the Commerce Secretary, Howard Lutnick, oversees chip exports.

## Energy
Over to energy, and to some relief, at least on paper, after Europe's cold and windless week.

First, the numbers for Belgium. According to an analysis by the consultancy AleaSoft, reported by Serbia Energy, last week's average Belgian wholesale power price was just under three hundred euros per megawatt-hour. Germany and the Netherlands were even higher, at over three hundred. The cause was wind. German wind output fell by about half from one week to the next, and Spain's by two-thirds. AleaSoft now expects prices to fall across most major European markets this week, as the wind picks up again. That is a forecast, and the weather has already surprised traders once this month.

Gas tells a similar story. FinScans, summarising a report from Oil Price, says the main European gas price, the Dutch TTF, dipped below eighty euros per megawatt-hour early on Monday, for the first time since early October. The reason given is a steady flow of American liquefied gas cargoes heading to Europe rather than Asia. But that price is still close to three times what it was a year ago. And European gas storage was sixty-one per cent full on Sunday, against seventy-four per cent at the same point last year. On Monday we told you it was sixty-three. So storage keeps draining quickly, and a long cold spell in January or February would test it.

Now to Brussels, and to the carbon market. On Monday, the European Parliament's environment committee adopted its position on reforming the Emissions Trading System, the scheme that makes power plants and factories buy a permit for every tonne of carbon dioxide they emit. According to the Parliament's press release, the vote was fifty-four in favour, thirty-one against and two abstentions. The members want a more gradual, four-step path for cutting the number of permits between twenty thirty-one and twenty forty, where the European Commission proposed two steps. They also want at least three-quarters of the money from selling permits to go to climate action, against half in the Commission's plan. Free permits for industry would be tied to approved plans for cutting emissions. And waste incineration would join the system from twenty thirty. For context, AleaSoft puts the price of one of those permits at about eighty-four euros per tonne at the end of last week. So every tonne a gas plant emits on a windless evening adds to the price of its electricity, which is one reason the debate matters for bills as well as the climate. This is a committee position, not law. The full Parliament votes in December, and then it must negotiate with the member states.

Those member states are busy too. According to the EU Business week-ahead agenda, energy ministers meet on Thursday and aim to agree their position on network charges, the part of your electricity bill that pays for cables and pylons. For Belgium, with Elia planning heavy grid investment, how those costs are shared matters for every household bill.

And one date to watch in Belgium. By this Saturday, the twelfth, the Belgian state and Engie aim to agree the main terms of the state taking over Engie's Belgian nuclear reactors. That deadline has already been moved twice, and there was no public update from either side over the past few days.

## Term of the day
Today's term is zero-shot. It came up in Amazon's new Chronos-3 forecasting models.

A model works zero-shot when it can do a task on data it has never been trained on, without any extra examples or tuning. The "shots" are examples. Zero-shot means none at all.

Think of an experienced chef walking into a kitchen they have never seen. They do not need a week of training on that particular oven. They look at the ingredients and start cooking, because they have cooked in hundreds of kitchens before. A zero-shot forecasting model is similar. It has learned from huge numbers of time series, so it can look at your sales history and forecast next week straight away.

For a product team, that changes the cost of trying an idea: you can test a forecast in an afternoon, instead of first collecting data and training a model for months.

## Outro
That's your Daily Brief for Tuesday. Keep an eye on the second day of the budget conclave, which starts at ten this morning, and on Saturday's nuclear deadline. Thanks for listening, Thomas, and I'll be back tomorrow.
