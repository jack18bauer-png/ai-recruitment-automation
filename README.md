# Amazon-ai-recruitment-automation
How I have a built a automation toolset at my work as a rec coordinator at Amazon. Similar to building a middlewear platform as well
**Built by Mahyar Shami** · Recruitment Coordinator · London, UK  
[LinkedIn](https://linkedin.com/in/mahyar-shami-66b06367)

> A portfolio summary of AI agents and automations I designed, built and run in my day-to-day work as a Recruitment Coordinator for high-volume early-careers hiring across EMEA.  
> This page describes **what I built and the results**. Source code, prompts, templates and all candidate or company data are deliberately left out, because they belong to my employer and contain confidential information.

* * *

## The problem

Coordinating interviews at volume is mostly repetitive, time-sensitive admin:

-   Contacting every new candidate to ask for their availability
    
-   Chasing candidates who don't reply
    
-   Chasing interviewers who haven't accepted their invites
    
-   Sending confirmations and day-before reminders
    
-   Keeping a tracker in sync with the ATS and the inbox
    

Each task takes about **3 minutes by hand**. Across 30 interviews a week that's hours of copy-paste, and every delay slows down the candidate experience.

## What I built

A set of AI agents and scheduled automations, built with **Amazon Quick** (an AI agent and workflow platform), connected to the ATS, Outlook, Slack and Excel. Together they run the interview coordination cycle from start to finish:

```
New interview request
        │
        ▼
1. Availability request ──► candidate contacted automatically within ~15 minutes
        │
        ▼
2. Candidate follow-up ───► reminder sent if there's no reply after 2+ days
        │
        ▼
3. Interview confirmation ► confirmation email drafted from the live interview details
        │
        ▼
4. Interviewer chase ─────► Slack DM, then email, if an invite is still pending
        │
        ▼
5. Day-before chaser ─────► candidate re-confirms; end-of-day digest of non-replies
        │
        ▼
6. Tracker refresh ───────► tracker rebuilt from the ATS and inbox, with changes and
                            items needing attention flagged automatically
```

| Automation | What it does | How it runs |
| --- | --- | --- |
| **Availability request** | Picks up new interview requests and sends the right regional or language template | Every 15 minutes |
| **Candidate follow-up** | Sends a short reminder to candidates who haven't replied, then logs it | Twice daily |
| **Interview confirmation** | Builds the confirmation email from the live interview record and attaches role-specific documents | On request |
| **Interviewer chase** | Escalates pending interviewer invites in stages: Slack first, then Slack plus email | Weekday schedule |
| **Confirmation chaser and digest** | Asks next-day candidates to confirm, then sends me a summary of who hasn't replied | Morning and afternoon |
| **Reply check** | Reads candidate replies and marks clear confirmations in the tracker. Anything unclear goes to me | Twice daily |
| **Tracker refresh** | Merges the ATS and inbox into the tracker, keeping manual notes and archiving candidates who have left | On request |
| **German to English translation tool** | Translates candidate emails for coordinators who don't speak German | Used by several colleagues |

## Design principles

-   **Safety checks before every send.** Each automation re-checks the live interview record immediately before it sends anything, so nobody gets a message about an interview that has moved or been cancelled.
    
-   **Human in the loop where judgement matters.** Unclear replies, reschedule requests and anything unusual are flagged to me, never actioned automatically.
    
-   **Each stage happens once.** Every chase or reminder is logged, so nobody is contacted twice for the same thing.
    
-   **Safe to resume.** Progress is saved as it goes, so a dropped connection or a laptop that's switched off doesn't cause duplicates or lost work.
    
-   **Bilingual.** English and German templates for each programme and region.
    

## Results

| Metric | Target | Result |
| --- | --- | --- |
| Interviews coordinated per week | 22 | **30 on average (about 35% above target)** |
| Time to first candidate contact | 1 day | **About 15 minutes** |
| Time to schedule | n/a | **Under 48 hours on average** |
| Manual work per task | about 3 minutes | **Close to zero** |
| Time saved | n/a | **3+ hours per week** |
| Team impact | n/a | Translation tool used by several colleagues; I've shared guidance on building AI tools across the team |

## Tools and skills

`Amazon Quick (AI agents)` · `Python` · `Excel automation` · `Outlook` · `Slack` · `ATS integration` · `Scheduled workflows` · `Prompt design` · `Process mapping`

Earlier automation work: a **Google Gemini** reporting dashboard that consolidated five team trackers, an automated role-allocation workflow, and outreach automation with HubSpot, Apollo and Jasper AI.

* * *

*Interested in how I approach recruitment automation? Get in touch via* [*LinkedIn*](https://linkedin.com/in/mahyar-shami-66b06367)*.*
