![Saturday's Schedule](images/saturday.jpg)

# Feature Branching is Evil

The slide deck of the session can be found [here](https://speakerdeck.com/tdpauw/socrates-fr-2016-feature-branching-is-evil).

There are 3 slides at the end with additional resources on the subject (one book and lots of blog posts).

##Notes

###Feature Toggles
Most be that have used it, were disappointed and wouldn't use it anymore because it is too complex.

Don't forget to remove unused Feature Toggles.

In a Lean Startup environment you probably won't do this, because this is too much complexity to handle on top of starting a business.

To track Feature Toggles, create a ticket in your ticketing system that you have to remove this. This can also help tracking dead code.

###GitHub Flow
For every feature a branch is created. Deployment to production is done from the Feature Branch (as opposed to deploying from master/trunk).

Works, but changes have to be small.

###Commit Size
It should be coherent. This helps for code review and for communicating intent to the rest of the team.

###Code Review
It is difficult to see the big picture when doing code reviews in a Trunk Based Development context. This is where a Feature Branch/Pull Request model helps.

If you don't use the Pull Request model and do after commit code review, you need a commitment of the team that code reviews are important and will be done.

What is the purpose of Code Review ? Share practices (when there is too little communication inside the team).

###Dead Code
There are tools for detecting dead code (in the Java community there is Sonar). 

The Definition of Done should make sure there is no dead code.

Kent Beck's rule: "_Everything that is not tested is dead code_"

##Outcome
Most of the problems with using long lived feature branches can be traced back too trying to implement too big features at once. Reducing the size of the features will remove lots of the impediments.

And have a decoupled code base and lots of tests.


