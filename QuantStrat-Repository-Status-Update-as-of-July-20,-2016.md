__(this info was grabbed out of the chat at #R-Finance today)__  

what has been already moved to github and what still resides on r-forge ?  

_From TradeAnalytics on r-forge:_   
**blotter and quantstrat** have been moved.  
**RTAQ (highfrequency)** and **FinancialInstrument** are still on R-Forge.  


_From ReturnAnalytics on r-forge:_  
only **PortfolioAnalytics** and **PerformanceAnalytics** have moved.  
**The rest** are still on R-Forge.  

**factorAnalytics** is moved too

Meucci, PortfolioAttribution, PAPages, Dowd and a few other odds and ends are still on R-Forge  
all of them need travis builds on github, drat repos, test/coverage infrastructure.  

many of them that were using a major.minor.svnrev versioning scheme really need to be updated with a post-commit hook on github to increment or assign a version number in some way
