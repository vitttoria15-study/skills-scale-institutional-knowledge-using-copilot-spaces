# OctoAcme — Project Board Setup Guide

## Purpose
Guide for setting up and maintaining a project board (e.g., GitHub Projects) for tracking work.

## How to Use
- Set up at the start of the planning phase.
- Use for all projects to ensure consistency.

## Board Structure
Use the following columns:
- **Backlog**: All potential work items.
- **Ready**: Prioritized items with clear acceptance criteria.
- **In Progress**: Work currently being done (limit WIP).
- **In Review**: Items awaiting code review or feedback.
- **QA**: Items under testing.
- **Done**: Completed and deployed items.

## Item Templates
For each item, include:
- Title
- Description
- Acceptance Criteria
- Priority (High/Med/Low)
- Estimate
- Assignee
- Labels (e.g., bug, feature, risk)

## Automation
- Use GitHub's built-in automation for moving issues/PRs.
- Auto-move PRs to "In Review" when opened.
- Auto-move to "Done" when merged.

## Maintenance
- Groom backlog weekly.
- Update items daily during standups.
- Archive completed items monthly.

## Checklist for Board Setup
- [ ] Project board created.
- [ ] Columns configured as above.
- [ ] Automation rules set up.
- [ ] Initial backlog populated.
- [ ] Team trained on usage.