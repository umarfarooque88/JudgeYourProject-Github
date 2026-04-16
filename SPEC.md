# Project Judge - GitHub Repo Analyzer

## What It Does
User pastes a GitHub repo URL → gets instant feedback on how impressive it is to recruiters

## Core Features
1. **GitHub Repo Input** - Paste any GitHub repo URL
2. **Auto-Fetch Data** - Stars, forks, commits, contributors, languages, description, README
3. **LLM Analysis** - Uses Gemini to evaluate and provide feedback
4. **Scoring** - "Recruiter Appeal Score" with breakdown
5. **Improvement Tips** - What's missing, how to fix

## Tech Stack
- GitHub REST API (no auth for public repos)
- Gemini 2.0 Flash API
- Vanilla HTML/CSS/JS (single file for simplicity)

## UI/UX
- Dark theme with neon accents (cyberpunk/hacker aesthetic)
- Animated typing effect for results
- Cards for different feedback sections
- Simple: input → loading → results flow
- Responsive design

## Display Sections
1. **The Verdict** - Overall score with fun emoji rating
2. **What Recruiters Love** - Positive highlights
3. **What's Missing** - Gaps in the project
4. **README Tips** - How to improve the readme

## Acceptance Criteria
- [ ] Input accepts GitHub URLs (various formats)
- [ ] Fetches repo data via GitHub API
- [ ] Sends data to Gemini for analysis
- [ ] Displays animated results
- [ ] Shows score, pros, cons, README tips
- [ ] Works on mobile