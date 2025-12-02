# chaoslink-Nadybot

Module coming soon. For a temp measure, follow these instructions:

Custom Nadybot is taking me a little bit of time. For the time being you can get Chaoslink feed to your bot using this method below:

!send tell Chaoslink !register (default is superadmin for !send tell command), or sign into the bot toon and /tell Chaoslink !register

Then add the route "aotell(Chaoslink*)" example:
route add aotell(Chaoslink*) -> aoorg(CHANNEL) remove-popups(remove-links=true)
route add aotell(Chaoslink*) -> aopriv(CHANNEL) remove-popups(remove-links=true)
route add aotell(Chaoslink*) -> discordpriv(CHANNEL) remove-popups(remove-links=true)
