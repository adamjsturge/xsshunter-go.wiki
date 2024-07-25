### Why Golang?
I think Golang is my favorite language for web based applications, so that's why I picked it. Also it's fasted

### What are you using for frontend?
I had a long thought about which javascript frontend framework I wanted to use (tied between React and Svelte); however, I ended up going against it. I wanted to have as little dependencies as possible so I decided to do it in HTML, Javascript, and CSS. This is a single page application that is pretty simple. I made some basic helper functions to make code more readable (it's pretty trash but I like it).

### How do I do notifications?
For notifications xsshunter-go uses shoutrrr.
To make your own notification URL, go to https://containrrr.dev/shoutrrr/v0.8/services/overview/ 

### Why are you using shoutrrr when you don't want dependencies?
I know that above I said I wanted to minimize dependencies but I had to make a judgement call at each time. Shoutrrr felt super worth it. I was looking at different notification libraries and after I found shoutrrr it felt perfect and supported a large number of services. I almost made my own stuff but it didn't feel worth it. I wanted to make a way for you to do custom webhooks but I didn't like it. I couldn't find a secure and simple way to do it. 

I really like gotify and was almost thinking of making people use some microservice for notifications but wanted it to be as simple as possible.

### Why did you start this?
I made my own fork of XSSHunter-express a while ago. To add slack notifications for work and ended up doing discord notifications as well. I liked it but I felt like it wasn't good enough. When I started to go to my own fork and update some stuff I ran into so many issues. Instead of struggling with previous design decisions I wanted to make it from scratch. Saying that, a lot of the backend structure is from the original, I had my own fork open on another monitor while I was coding. I didn't want to touch that initial script at all, so I was working on making my API compatible with it. For the first have, I wanted to be able to drop the Vue dashboard while making my own and letting people decide. Then I changed my mind. So I don't think it just drops in. Haven't tried

### What's next?
I want feature parity to the original and then start building my own features that will be super cool. I hope you stick around to see me do it!

### Why use Postgres over Sqlite?
I'm not here to argue on databases. Sqlite is really easy to setup for users and pretty standard for self-hosted things but I think it has it's own issues. So if you want a more stable and plan to use the application at a higher rate (many db calls) then you want to do postgres. I suggest that if postgres is a little harder for you on your current system do sqlite and then if end up needing more do postgres! Feel free to ask me any questions.