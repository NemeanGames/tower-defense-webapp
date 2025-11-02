# AGENT_BOOTSTRAP_v4.1 Guide

This document outlines the orchestrator v4.1 bootstrapping process using the parallel orchestrator model for ChatGPT Codex projects.

## Overview

The orchestrator manages parallel agents to scaffold a project from design through deployment. Use this guide to understand the phases and deliverables.

## Phases

1. **Phase 0 – Define the Intent**  
   - Specify project goal, tech stack, platform, mode, and max workers.

2. **Phase 1 – Bootstrap Setup (GitHub)**  
   - Create the repository, add README, .gitignore, LICENSE, and this guide.

3. **Phase 2 – Switch to ChatGPT Codex Mode**  
   - Open the project in ChatGPT Codex environment with internet enabled and paste the orchestrator start prompt.

4. **Phase 3 – Define Parallel Work Packets**  
   - Split the project into independent packets (e.g., design, data schema, core engine, UI, economy, audio, persistence, QA) so sub‑agents can work concurrently.

5. **Phase 4 – Aggregator & Quality Gates**  
   - After packets finish, run linting and tests. Verify acceptance criteria (game loop, towers, enemies, win/lose, state persistence, accessibility, no console errors).

6. **Phase 5 – Deployment & Docs**  
   - Deploy static content via GitHub Pages or Vercel. Update README with summary, controls, development instructions, and live URL. Tag releases and update the audit log.

7. **Phase 6 – Extended Mode Governance**  
   - Configure CI workflows, issue templates, CODEOWNERS, env examples, and dashboard.

8. **Phase 7 – Human Fallback (Agent Mode)**  
   - If automation is blocked (e.g., secrets needed), enter Agent Mode for manual intervention, then resume.

## Notes

- This guide is a placeholder. Customize phases as needed for your project.
- The orchestrator requires manual confirmation for external side effects (repository creation, deployments).
