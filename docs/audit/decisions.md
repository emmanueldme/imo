• Node.js version and package manager.
my decision:node.js 24 and npm
why:for fast installing

• Framework, TypeScript strict mode, and ORM.
my decision:Typescript strict mode and prisma latest version
why:because it does not have data type issue

• Where the database runs. If Docker will not run on your laptop, say so and choose a local install.
my decision:Local install
why:because i have on my laptop  

• Unit testing tool, end-to-end testing tool, and linting.
my decision:vitest for unit testing,playwright,Eslint
why:all of the test are good ffor java script 

• Test coverage, and why it covers core logic only.
my decision:
why: because i prioritise critical business logic instead of testing every line.

• Database migrations rule. Who creates them and who runs them.
my decision:the agent may create but never apply them,i am the one that will create it 
why:because i want to be the one to command it to avoid unneccessary things

• Git rule. What the agent may commit and whether it may push.
my decision:commit to feature branches but never push
why:so that it wont push things that are supposed to be private like .env or pushing texting ideas for users which  may cause problem

• Plan approval rule, and the maximum task size per step.
my decision:plan approval rule must be from me and maximum task should be 1 at a time
why:because it helps to break work into smaller tasks makes it easier to review and debug.
