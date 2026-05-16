## Week 2 — 16 February

### User history / service / search / profile / community topics
- User history
- Service (offer / need)
- Search limitations
- Semantic search
- Profile-based need matching
- Offer diversity
- Multi-location support (more than one location)
- Extraordinary offers = net credit count (hours)
- Commenting and rating
- Diversifying / deepening profiles
- Suggesting ideas while creating a service
- Created services not being seen (we DO NOT want this — that's how I understood it)
- Encouraging users to complete their profiles (badges, etc.)

---

### How should the "promotion" (ranking) algorithm for a service work?

### Signals to use (based on your list)
- **Most recent service date** (activity / freshness)
- **Registration date** (new-talent encouragement / new-user boost)
- **Rating**
- **Distance**
- **Showcase by editors / moderators** (Editors' Pick)

### (AI Suggestion) Simple scoring skeleton
> **Note:** The formula below is *not from the meeting notes*; it is an **AI-drafted** placeholder approach.
> The goal is to provide a starting point for combining signals under a single "ranking score."

- `FinalScore = w1*Relevance + w2*Rating + w3*Distance + w4*Freshness + w5*NewUserBoost + w6*EditorBoost`

> **(AI Suggestion) Relevance explanation:** "Relevance" here can be thought of as *semantic match + profile/interest alignment (tag history)*.

---

### How should rating work for the search engine? (design notes)
- Content / listing quality (description completeness, tag appropriateness)
- User reputation (completion / cancellation rate, report / complaint signals)
- Personalization (recommendations based on interests + past tags)
- Diversity / exploration: occasionally surface service types that have never been recommended before

---

### Admin Panel

### Community graph (Social Network Analysis)
- "Who received / gave how much from whom" graph (directed weighted graph)
- Metrics:
  - Betweenness centrality
  - Eigenvector / degree centrality
- PageRank algorithm (influence / trust / network importance signal)

### Moderation / operations metrics
- In the admin panel: **how long has each post been pending?** (pending time)
- Editors' Pick management
- Reach out with offers to users who haven't been active for a long time (re-engagement)
- Activity requirements (policy / rule enforcement)

### Net vs. gross hours logic
- Net vs. gross hours (like the hazelnut-picking example)
- Extraordinary offer → link to net credit count

---

![IMG_5854](https://github.com/user-attachments/assets/3ae724ac-4e93-4432-925c-5e0df9e3bbd9)

---

## Week 3 — 23 February

### Milestone management
- Milestone = **date + deliverable**
- You need to have many milestones
- The number of milestones we present to the client:
  - Milestones shown to the client
  - Our own internal milestones (we will add these)

---

### Presentation (communication & demo strategy)

### What should I present to communicate well?
- Create 2–3 ideas → present with a mockup → even if the client isn't interested, you collect feedback
- Move from "unknown → known": clearly mark uncertain features
- "We don't want silence": even if the infrastructure exists, if you don't show a feature the project looks like "nothing"

### Presentation plan
- Scenario: what will we demo end-to-end?
- Who will present?
- Who will take notes?
- Who will watch the client "like an eagle"? (catching reactions / questions)
- Data preparation: how will the demo dataset be prepared?
- Mobile deployment: expectations for the first presentation (at least a plan + mock + pipeline)

---

### Engineering process notes
- Take pull requests seriously
- Protect the main branch
- Everything must go through a PR
- Establish clear PR conventions
- Recommendation algorithm: extract the idea → plan it (implementation comes later)

---

## Week 4 — 2 March

### General discussion (presentation delivery)
- "Few features" is not what I want: few but **meaningful, end-to-end value-driven** flows.
- The scenario must be **consistent** (same story end-to-end, uninterrupted flow).
- **Usernames should be realistic** (realistic demo data).
- The presenter must **own the situation** (knowing the flow genuinely, not by rote).
- Stay **engaged** with the audience.

### Talking to the team (demo setup & flow)
- Activities done "on the move" (mobile) and activities on the "big screen" (desktop / presentation) are different → **separate the roles**.
- System goal: **offer management** → we will show this "smoothly."
- **No login allowed** during the demo.

### Development progress & PR discipline
- Visibility that clearly answers "how is development progress going?":
  - issue → branch → PR → review
- PR criteria:
  - Review (at least 1 reviewer)
  - The PR author should not "occupy" everyone (don't block the whole team with a single PR / keep PRs small)
  - Unit test expectation (at least for critical flows)
- "I need to have PR skills" → PR description, scope management, small commits.
- **UNIT TESTs are a must!**

---

## Week 5 — 9 March

### Presentation

---

## Week 6 — 16 March

### Talking to our team

#### Working with AI and team-internal control
- When working with AI, things can spiral out of our control at some point.
- Yes, everyone has their own specific role; but after a while team members may not fully know what each other is doing.

#### PR logic ???
- How are we opening PRs?

#### Milestones
- "When is the next milestone?"
- "What are our milestones?"
- Milestones must have a clear logic.
- Every milestone must have:
  - a specific date,
  - specific deliverables.

#### Recommendation algorithm planning
- There is a lot to do for the recommendation algorithm.
- It contains multiple milestones inside it.
- For that reason, it must be in a working state by a specific date.
- To do this:
  - the MVP must be defined,
  - a clear scenario must be set,
  - data cleaning must be done,
  - mock data must be made rich enough.

#### Issue and milestone relationship
- I should open milestones and link some issues to those milestones.
- If things don't get finished on time, I must be able to clearly show:
  - why it wasn't completed,
  - how much was completed,
  - how we will recover the remaining part.
- The core topic here is **planning**.

#### Deadline discipline
- We must not miss the deadlines we set for ourselves.
- If there is risk, we should make it visible in advance through the milestones and plan.

#### Roadmap feedback
- The roadmap was not liked.
- A more reasonable, date-based, deliverable-focused, and realistic roadmap needs to be prepared.

---

## Week 7 — 23 March

### User experience and review of the past week
- Following the professor's question, we discussed **what was done to improve user experience** over the past week.
- We went through the improvements made and the contributions inside the team.

### PR and code review
- PRs opened by everyone and the code they wrote were reviewed at random.
- The goal: does each person actually know what the code they wrote does?

### Recommendation system expectation
- The professor clearly stated that **next week he wants to see the recommendation system working**.
- In other words, this topic is no longer at the idea or plan level — it is expected to be at a **demonstrable output** level.

### Milestones and risk management
- We discussed what we would do if we couldn't meet the deadlines of the milestones we created.
- At this point, what the professor especially emphasized was:
  - there should always be a **backup plan / Plan B**,
  - risky work should not be tied to a single scenario.

---

## Week 8 — 30 March

### Focus on planning and tracking
- One of the core things we need to learn in this course is not only writing code, but also running the **planning** and **tracking** processes correctly.
- The discussion focused on how the work done in the project is tracked and how that progress is made visible.

### PR review approach
- It was discussed that during a PR review, looking only at whether the code runs is not enough.
- The following points must be checked during review:
  - whether the change is **consistent with the PR description**,
  - whether the code actually does the work described,
  - whether the contributor understands the code they wrote.
- Asking only Copilot or other AI tools is not enough; the written code must be understood and verified.

### Unit test expectation in PRs
- Opened PRs must contain not only the implementation but, where possible, also **unit tests**.
- This was emphasized as important for both code quality and a healthy review process.

### Milestone and issue tracking
- Even though tracking is done through milestones and issues, this alone is not enough.
- The key question that came up: how do we track whether the people assigned to issues are actually making progress?
- That is, tracking does not mean only listing planned work — it also means making visible whether that work is actively progressing.

---

## Week 9 — 6 April

### Strengthening the mobile side
- It was discussed that the project needs to be **more strongly supported by mobile features**.
- The mobile side should not remain a secondary area; it must become a visible part of the product experience.

### Importance of the feedback mechanism
- The **feedback** part of the system needs to be stronger.
- It is important to build a structure that better reflects user experience and interaction.

### Reflecting the environment and experience
- The environment the platform provides and the experience it offers to the user must be reflected better.
- That is, the system should not only work technically — it should also deliver a strong and understandable experience from the user's perspective.

### Media support for mobile devices
- Content like images and video are **very likely and important use cases, especially for mobile devices**.
- For this reason, media-supported interactions should be considered within mobile usage scenarios.

### Date information and tracking features
- Adding **date information** and **tracking features** to the system was discussed as beneficial.
- Some points that could be valuable to track:
  - which types of activities happened when,
  - which content or actions attracted more interest,
  - which areas saw almost no demand.
- To make this kind of information more understandable, the following can be used:
  - charts,
  - timeline structures,
  - and similar visual tracking mechanisms.