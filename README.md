<div align="center">

<a href="https://cuni-sprout.github.io/"><img src="https://cuni-sprout.github.io/assets/logo/sprout_wordmark.webp" width="320" alt="SPROuT logo: the word SPROuT in green and blue letters with leaves growing from them"></a>

<a href="https://cuni-sprout.github.io/day3/"><img src="https://cuni-sprout.github.io/assets/logo/sprout_badge_save_ring.png" width="132" alt="Day 3 badge: Save"></a>

# SPROuT Day 3 mini project: Apply version control to a messy project

**A hands-on team exercise to apply Day 3 concepts: repositories, commits, branches, Pull Requests, and review.**

**SPROuT: Science Powered through Reproducibility, Openness, and Teamwork** (MB120C26), a course of the Faculty of Science, Charles University. This repository holds the mini project of Day 3, SAVE: a messy project for your group to put under version control.

**[Day 3 slides](https://cuni-sprout.github.io/SPROuT-Day3/)** · [PDF](https://cuni-sprout.github.io/SPROuT-Day3/current/presentation.pdf) · [Day 3 repository](https://github.com/CUNI-SPRouT/SPROuT-Day3) · [Course website](https://cuni-sprout.github.io/) · [Forum](https://github.com/orgs/CUNI-SPRouT/discussions)

| **📚 Course** | **⚙️ Technical** | **✅ Exercise** |
|:---:|:---:|:---:|
| [![day: 3 of 5](https://img.shields.io/badge/day-3_of_5-226F87?style=flat-square&labelColor=1E2A22)](https://cuni-sprout.github.io/day3/) | ![language: R](https://img.shields.io/badge/language-R-226F87?style=flat-square&labelColor=1E2A22&logo=r&logoColor=F3EFE3) | ![difficulty: intermediate](https://img.shields.io/badge/difficulty-intermediate-E9B949?style=flat-square&labelColor=1E2A22) |
| ![type: mini project](https://img.shields.io/badge/type-mini_project-1A5E58?style=flat-square&labelColor=1E2A22) | ![tools: Git · GitHub](https://img.shields.io/badge/tools-Git_%C2%B7_GitHub-226F87?style=flat-square&labelColor=1E2A22) | ![⚠️: intentionally messy](https://img.shields.io/badge/⚠️-intentionally_messy-B54A33?style=flat-square&labelColor=1E2A22) |
| ![topic: Version control](https://img.shields.io/badge/topic-Version_control-1A5E58?style=flat-square&labelColor=1E2A22) | ![duration: 30 min](https://img.shields.io/badge/duration-30_min-226F87?style=flat-square&labelColor=1E2A22) | [![Licence: CC BY 4.0 for content, MIT for code](https://img.shields.io/badge/CC_BY_4.0_%C2%B7_MIT_code-1E2A22?style=flat-square)](LICENSE.md) |

</div>

## About this exercise

This mini-project is part of the **SPROuT Day 3: SAVE** session, where you learn never to lose your work again through version control. This practical exercise brings together all the concepts from today's course.

## 🎯 Objective

Turn a messy project into one shared repository, and improve it together. Work in groups of four. You set the repository up together; then each of you solves one problem on your own laptop, on your own branch, and brings it into `main` with a Pull Request that someone else has reviewed.

## 📋 The Scenario

A research team has collected forest inventory data and started to analyse it, but the project is a disaster! There is no version control, the scripts run only on one person's laptop, and nobody has written down what is what. Several people need to work on it at the same time.

## ⏱️ The core: 30 minutes

**Download this project, do not clone it.** You practise turning an ordinary folder into a repository.

Keep this page open in your browser during the exercise: problem 3 replaces the README in your own repository.

### 1. Together, at one laptop (about 10 minutes)

One of you types, the others watch and check each step.

1. Download the project from its [latest release](https://github.com/CUNI-SPRouT/Day3-mini_project/releases/latest): under **Assets**, click **Source code (zip)**, then unzip it.
2. Find the folder that holds `README.md` and rename it, for example to `forest-project`. Your repository on GitHub gets the same name.
3. Make the folder an RStudio project: **File > New Project > Existing Directory**, then choose the folder (in Positron, open the folder with **File > Open Folder**).
4. In the R console, run `usethis::use_git()`. Agree to the commit (and to the restart in RStudio).
5. Run `usethis::use_github(protocol = "https")`. Your repository opens on GitHub. It is public.
6. On GitHub, invite the other three: **Settings > Collaborators > Add people**. They accept the invitation in the email or at `github.com/<OWNER>/<REPO>/invitations`, **before** they clone; without it, they cannot push.
7. Share out the [four problems](#-the-four-problems), one each.

### 2. Each on your own laptop (about 12 minutes)

1. Clone your group's repository into a folder that is not inside another project. The person who published it already has it and skips this step.

   ```r
   usethis::create_from_github(
     repo_spec = "<OWNER>/<REPO>",
     destdir = "<DIRECTORY>",
     fork = FALSE
   )
   ```

   Write the directory with forward slashes, for example `"C:/Users/<you>/Documents"`.

2. Make a new branch, with the name from the table below. In RStudio, keep **Sync branch with remote** ticked; in Positron, the first push is **Publish Branch**.
3. Solve your problem. Leave all the other files as they are, and do not move any file yet: that would break the paths of the others.
4. Stage **only the files of your problem**, commit with a useful message, and push your branch.
5. On GitHub, create a Pull Request into `main`, with a title and one sentence on what you changed and why.

### 3. Review and merge (about 5 minutes)

1. Review one Pull Request: problem 1 reviews problem 2, problem 2 reviews problem 3, problem 3 reviews problem 4, and problem 4 reviews problem 1. You find it on GitHub under **Pull requests**; if it is not there yet, help that person. Look at **Files changed**, comment on one line and submit the review.
2. Read the comment on your own Pull Request and reply if you like. You do not need to change anything more.
3. Merge your own Pull Request and delete the branch on GitHub.
4. When all four are merged, switch to `main` on your laptop and pull.

**Done when** each of you has one merged Pull Request.

### 4. Post to the forum (about 3 minutes)

See [Deliverables](#-deliverables).

## 🧩 The four problems

Each problem is in different files, so your branches do not get in each other's way.

| | Problem | What to do | Files to commit | Branch |
|:---:|---|---|---|---|
| **1** | `analysis.R` runs only on John's laptop | Delete the `setwd()` line, write every file path with `here::here()`, and save into a folder `Outputs/` | `analysis.R` | `analysis-paths` |
| **2** | `data_processing.R` runs only on John's laptop | The same as in problem 1 | `data_processing.R` | `processing-paths` |
| **3** | `README.md` describes this exercise, not the project | Replace all its text with three lines of your own (see below) | `README.md` | `project-readme` |
| **4** | A file made by a script is in the repository | Delete `plot_data_processed.csv` (once problem 2 is merged, `data_processing.R` makes it again) and add the line `Outputs/` to `.gitignore` | `plot_data_processed.csv`, `.gitignore` | `ignore-outputs` |

**Problems 1 and 2:** add this line to your script, below the `library()` line. It makes the folder `Outputs` on every laptop where the script runs:

```r
dir.create(here::here("Outputs"), showWarnings = FALSE)
```

A path then looks like this: `here::here("Outputs", "my_table.csv")`. The data files stay in the main folder: `here::here("my_data.csv")`. The new files in `Outputs/` appear among the changes until problem 4 is merged; do not commit them.

**Problem 3:** write one line for each point. `IMPORTANT_NOTES_READ_THIS.txt` and [Files Provided](#-files-provided) help.

1. What is the project about?
2. What are the two raw data files?
3. Which scripts do you run, and in what order?

**How to check your solution before you commit:**

- **Problem 1:** restart R (in RStudio: **Session > Restart R**), open the script and click **Source**. It prints `"Analysis complete!"`, and `Outputs/` holds the two files it saves.
- **Problem 2:** the same way. It prints `"Data processing complete"`, and `Outputs/` holds the file it saves.
- **Problem 3:** someone who has never seen the project knows from your README what to run.
- **Problem 4:** among the changes you see one deleted file and one modified file.

## 🎓 Deliverables

Post one reply per group to [the Day 3 mini-project thread of the forum](https://cuni-sprout.github.io/go/day3-mini/):

1. the link to your group's repository;
2. one sentence on how you shared the work.

## 🚀 Go further

If you have time, or after class:

1. **Cause a merge conflict on purpose and solve it.** Two of you make a new branch each and change the same line of `README.md`, each differently. Open two Pull Requests and merge the first. The second one now has a conflict: solve it on GitHub.
2. **Repair `visualization.R`.** It has the same problem with paths, and it reads files that the other two scripts save. Wait until problems 1 and 2 are merged, pull, and run both scripts first. Then change the paths, make a branch, and open a Pull Request.
3. **Tidy the folders** as on Day 1: data into `Data/Input/`, scripts into `R/`. One person does it, in one Pull Request, because it changes the paths in every script.
4. **Clean the code** as on Day 2: names, script structure, pipes, and no overwritten objects. `helper_functions.R` holds functions that the scripts could use.

## 📁 Files Provided

- `forest_inventory_data.csv` - Tree measurements (DBH, height, age, species), raw data
- `environmental_measurements_backup_old.csv` - Environment of the plots, raw data (a misleading name: it is the current version!)
- `plot_data_processed.csv` - A table made by `data_processing.R`
- `analysis.R` - Main analysis
- `data_processing.R` - Summaries per plot
- `visualization.R` - Figures; needs files that `analysis.R` and `data_processing.R` save, so it runs last
- `helper_functions.R` - Functions that no script uses yet
- `IMPORTANT_NOTES_READ_THIS.txt` - Important information buried in a text file
- `project_TODO_list.txt` - The team's long list of tasks; you do not need it for the core

## 🆘 If You Get Stuck

- Ask your group: someone has probably just solved the same step
- Look at the [Day 3 slides](https://cuni-sprout.github.io/SPROuT-Day3/): they show every step in RStudio, Positron, GitHub Desktop and the command line
- **Outputs or other files among your changes?** Leave them unstaged and commit only the files of your problem
- **Committed on `main` by mistake?** Make your branch now: the commit comes along, and you push the branch. If you have already pushed `main`, make the branch, add one more small change there and open the Pull Request with that
- **A merge conflict you did not plan?** Nothing is lost: read the markers, keep the right version, and commit
- Ask questions in the [forum](https://github.com/orgs/CUNI-SPRouT/discussions)

## 📄 Data and licence

The CSV files (`forest_inventory_data.csv`, `environmental_measurements_backup_old.csv`, `plot_data_processed.csv`) were generated for this exercise.

The exercise text and these data files are licensed under the Creative Commons Attribution 4.0 International Licence (CC BY 4.0) and the R scripts under the MIT Licence; the SPROuT logo and Ondřej Mottl's personal photos are excluded, and third-party material keeps its own terms. See [LICENSE.md](LICENSE.md). When reusing the material, credit: SPROuT: Science Powered through Reproducibility, Openness, and Teamwork (MB120C26), Ondřej Mottl and contributors, Charles University, with a link to https://cuni-sprout.github.io/.

## 📚 Related Resources

- [SPROuT Day 1](https://github.com/CUNI-SPRouT/SPROuT-Day1): Project organization and structure
- [SPROuT Day 2](https://github.com/CUNI-SPRouT/SPROuT-Day2): Code hygiene and {tidyverse}
- [SPROuT Day 3](https://github.com/CUNI-SPRouT/SPROuT-Day3): Version control
- [Happy Git with R](https://happygitwithr.com/): Comprehensive Git guide for R users
- [GitHub Docs](https://docs.github.com/en/get-started): Official GitHub documentation
- [usethis documentation](https://usethis.r-lib.org/): R package for project setup

---

Good luck! 🚀

**Instructor**: Ondřej Mottl  
**Institution**: Department of Botany, Faculty of Science, Charles University  
**Laboratory**: [Laboratory of Quantitative Ecology](https://ondrejmottl.github.io/lab/about_the_lab.html)
