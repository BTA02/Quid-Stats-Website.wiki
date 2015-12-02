Welcome to the Quid-Stats-Website wiki!

These are things I need to do yet

Reorganized a ton of stuff. Namely:

deleted a ton of repeated HTML code. There's now a base layout.erb which has all of your CSS and JS includes. Each page is inserted into the yield in the middle of the page. Everything should work the same.
added Dotenv, a nice ruby utility that reads out of a local .env file on startup. I'm not sure how you're setting your api keys and stuff now (globally, probably?) but now you just make a file in the folder that stores it. MAKE SURE NOT TO CHECK IT INTO GIT.
Ran main.js through the Sublime Text JS Linter which popped up a bunch of errors (mostly missing semi-colons, but also some other things). I'd go through and make sure everything makes sense. It's worth noting that I couldn't get stats to show up with this version. Worth nothing that your time filter was also giving me issues, so I commented it out of the views. It seems like it's a JS issue since, when clicking go, I didn't see any HTTP requests get fired. It also could be because I branched off of a slightly older commit (37efc49), which also could explain the merge conflicts.
Your original issue was that you had hella copies of each js library in weird places. They're now all standardized into public/lib. To install them, use bower (first npm install -g bower, then bower install), a front-end js manager. These typically shouldn't be checked into source (because they can be reinstalled for each new person/environment). In your case, you may want to do that since heroku won't by default run bower install in a ruby project. Your other options is to change the heroku buildpack per these instructions so that you can install node-based things too (which bower is).

Hopefully this helps more than it hurts and will let you develop with fewer tricky issues. Let me know if you need explanations on anything.

