# FDE Level-Up Program (Ksquare): code

**New here?** Use the setup guide shared in the cohort channel. The program runs on AWS.

| Folder | What it is |
|---|---|
| `claims-app/` | ClaimDesk, the claims app for Meridian Mutual (Project 1, Days 1 to 22) |
| `warmup/`, `server/` | Day 3: Terraform files for one bucket, and for one small server running ClaimDesk |
| `days/` | The task for each day (what to build and how it is checked) |

## Day 4: Kubernetes application lifecycle

<p align="center">
  <img src="days/day-04/docker.png" alt="ClaimDesk and PostgreSQL containers running in Docker" width="900">
</p>
<p align="center"><em>ClaimDesk and PostgreSQL running locally before Kubernetes deployment.</em></p>

### Day 4 walkthrough

| | | |
|---|---|---|
| ![Day 4, step 1](days/day-04/day-04-01.png) | ![Day 4, step 2](days/day-04/day-04-02.png) | ![Day 4, step 3](days/day-04/day-04-03.png) |
| ![Day 4, step 4](days/day-04/day-04-04.png) | ![Day 4, step 5](days/day-04/day-04-05.png) | ![Day 4, step 6](days/day-04/day-04-06.png) |
| ![Day 4, step 7](days/day-04/day-04-07.png) | ![Day 4, step 8](days/day-04/day-04-08.png) | ![Day 4, step 9](days/day-04/day-04-09.png) |

<p align="center"><em>Day 4 in order of work, from local Docker to the Kubernetes lifecycle.</em></p>

Full write-up with commands and outputs: [days/day-04/notes.md](days/day-04/notes.md)

Every day has two Git tags: `day-NN-start` (where the day begins) and `day-NN-solution` (a working answer). The next day always starts from the previous day's solution, so nobody carries yesterday's gaps forward.

```bash
git fetch --tags
git checkout day-01-start
```
