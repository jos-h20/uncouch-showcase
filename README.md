# Uncouch: a run-walk coach for iPhone

Uncouch takes you from one minute of running to a full hour over 16 weeks. Press Start, put your phone away, and a voice coach tells you when to run and when to walk.

I built it on my own with Claude Code. It's [on the App Store](https://apps.apple.com/us/app/uncouch/id6795278380), and the first week is free.

<p>
  <img src="images/home.jpg" width="200" alt="Uncouch home screen showing Week 5, Day 1 and a Start Workout button">
  <img src="images/running.jpg" width="200" alt="A workout in progress, with 5:57 left to jog in round 1 of 4">
  <img src="images/schedule.jpg" width="200" alt="The schedule for Week 5, with three workouts on the days the runner chose">
  <img src="images/history.jpg" width="200" alt="A calendar of finished runs, with the distance for each one">
</p>

## What it does

- **Coaches you by voice**, even with your phone locked. Music gets quieter while the coach talks, and podcasts pause and pick back up.
- **Fits your week.** You choose your running days, and the plan adjusts if you miss one.
- **Tracks your distance** with GPS.
- **Shows your workout on the lock screen**, with a pause button.
- **Keeps your workouts on your phone.** No account, no ads and no subscription.

## The hardest bug: the coach went silent when my phone was locked

On my own runs, the voice coach would go quiet for minutes at a time.

Claude Code added logging to the app. I ran with it on my phone and gave Claude the logs. It turned out to be two problems that sounded the same:

1. **iOS was blocking the coach's audio** while a podcast played.
2. **iOS was putting the app to sleep** between prompts.

We fixed each one. The coach now briefly pauses your podcast to speak, and location tracking keeps the app awake for the whole workout.

**Fixing it made the app better in two ways.** Location tracking gave Uncouch its distance tracking. And while we were working on the lock screen, Claude suggested a Live Activity: a card that shows your current interval and a pause button without unlocking your phone. I liked the idea, we built it, and it's one of the best upgrades the app has had.

## How it was built

- **Swift and SwiftUI**, using only Apple's own frameworks
- **Claude Code wrote the code.** I decided what to build, tried it on my own runs, and reported what was wrong.
- **Started in March 2026** and released on the App Store in October 2026

**Find me:** [kansomedia.com](https://kansomedia.com) · [LinkedIn](https://www.linkedin.com/in/joshoverly) · [GitHub](https://github.com/jos-h20)
