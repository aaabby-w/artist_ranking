# Art Request Tracker
**Huale (Abby) Wang · Lead Game Designer & Project Coordinator**  
*Gate of All Beings · Community game in development*

How does a reviewer know which piece of art needs a decision, and how does the artist know what to change? I built a work-order tool around that handoff for our game's art team. The interface is in Chinese, the team's working language. Both screens below use fictional demo records.

### Finding the next piece of work
An artist can browse open briefs by category. Claiming a brief moves it into the artist's own queue. I separated work in progress from work awaiting review so a reviewer can find submissions without opening every task.

![Demo task board with category and workflow filters](board.png)

### Keeping feedback with the submission
In the example below, an artist has submitted a card illustration for review. The task keeps the brief, submission link, artist credit and delivery note together. A reviewer can approve it or return it with a reason. If it needs revision, the artist sees the feedback on the same task.

![A sample card illustration awaiting review with the brief and delivery note together](review.png)

### What I built and what comes next
I built the web interface on GitHub Pages and used Supabase for accounts, task records and file storage. I also proposed linking approved submissions to asset records so the team could trace a file back to its request and reuse the artist credit. That integration is still in the planning stage. To evaluate it, I would track how often a coordinator has to re-enter a credit or ask which file was approved.
