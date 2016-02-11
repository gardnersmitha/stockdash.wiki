##User Stories

###### Master Story
As an individual investor with limited time, I want one interface where I can review, manage, and make decisions on stocks that come across my radar, so that I can save time and more systematically inform my investment decisions.

###### Detail Stories
When I log in, I want to see a list of stocks that have been aggregated for me so I can quickly and reliably make decisions about what to do with them. 

When I'm looking at the list of stocks, I want to know where they came from and what got them back on my list today, so that I can inform my next decision. 

When I'm looking at the list, I want to be able to filter by source so that I can limit the number of stocks I'm looking at to a single context.

When I make a decision, I want to be able to tell the system that decision as quickly as possible so that I can process a good deal of stocks in a short amount of time. 

When I make a decision, I want to capture as many artifacts as possible so that I can understand the history of my decisions with this symbol. 

When I'm looking at a particular stock, I want to quickly be able to access the information I need to make a decision, so that I don't waste time searching or waiting for content to load. 

When I'm looking at a particular stock, I want to time box myself so that I can reliably process a stocks in a specific period of time (say, 2 minutes per stock). 

When I'm looking at a particular stock, I want to see the its history of reasons for being in the list and my decisions to that I can quickly remember the context.

I want to be able to find my history with a specific stock at any time, so that I can quickly recall my prior interactions with the stock and put new information in context. 


##Pseudocode

On a daily basis, process all the possible instances
- Fetch data from all sources
	- Get finviz data
	- Translate each ticker into an instance form
	- Check if the ticker has a 'mute' function turned on. If so, mark the instance as muted.
	- Insert all new instances into the db
- Fetch all data from alerts
	- check for mutes

When the page loads, set up the list of all stocks that haven't been processed (action = null)
- If a given stock appears more than once, only show it once. (select unique)
- Process the duplicate instances of the stock in a way that preserves their history
- Sort the stocks with the newest on top.
- Select the top stock on the list