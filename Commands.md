Note: <> denotes mandatory field, [] denotes optional field

***


### General commands:

**`/vote [name]`** votes for [name], or, if no arguments are given, a list of candidates is displayed

**`/results`** displays results of the election. Only operators can run this command while voting is enabled

***

### Election editing commands (OP required):


**`/election addcandidate <name> [name]`** adds all enumerated candidates

**`/election removecandidate <name> [name]`** removes all enumerated candidates, or use keyword "all" to wipe the candidate list

**`/election setvotes <name> <amount>`** sets vote count of candidate <name> to <amount>

**`/election start`** allows voting

**`/election end`** stops voting

**`/election resetvoter <name> [name]`** allows all enumerated voters to vote again, or use keyword "all" to wipe the voter list

**`/election setquestion <question>`** sets election question to <question>. If an election question is set, it will show on use of /vote

**`/election resetquestion`** resets election question to blank

**`/election resetelection`** wipes all election info, including candidates, voters, allow/disallow voting, and the election question