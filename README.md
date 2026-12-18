<div align="center">

<a href="https://cuni-sprout.github.io/"><img src="https://cuni-sprout.github.io/assets/logo/sprout_wordmark.webp" width="320" alt="SPROuT logo: the word SPROuT in green and blue letters with leaves growing from them"></a>

<a href="https://cuni-sprout.github.io/day3/"><img src="https://cuni-sprout.github.io/assets/logo/sprout_badge_save_ring.png" width="132" alt="Day 3 badge: Save"></a>

# SPROuT Day 3 mini project: Apply version control to a messy project

**A hands-on team exercise to apply Day 3 concepts: Git workflows, branching, pull requests, and merge conflicts.**

**SPROuT: Science Powered through Reproducibility, Openness, and Teamwork** (MB120C26), a course of the Faculty of Science, Charles University. This repository holds the mini project of Day 3, SAVE: a messy project for your team to put under version control.

**[Day 3 slides](https://cuni-sprout.github.io/SPROuT-Day3/)** · [PDF](https://cuni-sprout.github.io/SPROuT-Day3/current/presentation.pdf) · [Day 3 repository](https://github.com/CUNI-SPRouT/SPROuT-Day3) · [Course website](https://cuni-sprout.github.io/) · [Forum](https://github.com/orgs/CUNI-SPRouT/discussions)

| **📚 Course** | **⚙️ Technical** | **✅ Exercise** |
|:---:|:---:|:---:|
| [![day: 3 of 5](https://img.shields.io/badge/day-3_of_5-226F87?style=flat-square&labelColor=1E2A22)](https://cuni-sprout.github.io/day3/) | ![language: R](https://img.shields.io/badge/language-R-226F87?style=flat-square&labelColor=1E2A22&logo=r&logoColor=F3EFE3) | ![difficulty: intermediate](https://img.shields.io/badge/difficulty-intermediate-E9B949?style=flat-square&labelColor=1E2A22) |
| ![type: mini project](https://img.shields.io/badge/type-mini_project-1A5E58?style=flat-square&labelColor=1E2A22) | ![tools: Git · GitHub · usethis](https://img.shields.io/badge/tools-Git_%C2%B7_GitHub_%C2%B7_usethis-226F87?style=flat-square&labelColor=1E2A22) | ![⚠️: intentionally messy](https://img.shields.io/badge/⚠️-intentionally_messy-B54A33?style=flat-square&labelColor=1E2A22) |
| ![topic: Version control](https://img.shields.io/badge/topic-Version_control-1A5E58?style=flat-square&labelColor=1E2A22) | ![duration: 25–30 min](https://img.shields.io/badge/duration-25%E2%80%9330_min-226F87?style=flat-square&labelColor=1E2A22) |  |

</div>

## About this exercise

This mini-project is part of the **SPROuT Day 3: SAVE** session, where you learn never to lose your work again through version control. This practical exercise brings together all the concepts from today's course.

## 🎯 Objective

Apply everything you learned today to transform a messy forest analysis project into a properly version-controlled, collaborative research project. Work in teams to fix the code while practicing Git workflows including branching, pull requests, code review, and resolving merge conflicts.

## 📋 The Scenario

A research team has collected forest inventory data and started analyzing it, but the project is a disaster! There's no version control, files are disorganized, the code is messy, and multiple team members need to work on different parts simultaneously. Your team must initialize Git, set up proper collaboration workflows, fix the project issues, and practice professional Git/GitHub workflows.

## ⚠️ IMPORTANT: Download, Don't Clone

**DO NOT** clone this repository! You need to practice initializing Git yourself.

**Instead:**

1. **Download** the project from its [latest release](https://github.com/CUNI-SPRouT/Day3-mini_project/releases/latest): under **Assets**, click **Source code (zip)**
2. Extract it to your computer
3. Follow the tasks below to initialize Git yourself

This is critical practice for starting version control on existing projects!

## 🔍 What's Wrong?

This project has issues spanning all three days of SPROuT:

### Day 1 Issues (Project Organization)

- No `.Rproj` file
- No proper folder structure (`Data/Input/`, `Data/Processed/`, `R/`, `Outputs/`)
- Files scattered everywhere (data, scripts, outputs all mixed)
- Hardcoded absolute paths (`C:/Users/JohnDoe/...`)

### Day 2 Issues (Code Quality)

- Poor naming conventions and code style
- No script structure or documentation
- Violates immutability (overwrites original data)
- No use of pipes or tidyverse best practices
- Functions not documented or sourced properly

### Day 3 Issues (Version Control) - **YOUR MAIN FOCUS**

- **No Git repository initialized**
- No `.gitignore` file (or inadequate one)
- No LICENSE (intentionally missing - you'll add one as part of the exercise!)
- Poor README (needs team coordination to update)
- Generated output files not being ignored
- No collaboration workflow in place

## 📁 Files Provided

### Data Files (scattered in root)

- `forest_inventory_data.csv` - Tree measurements (DBH, height, age, species)
- `environmental_measurements_backup_old.csv` - Plot environmental data (misleading name - it's actually current!)
- `plot_data_processed.csv` - Generated output (shouldn't be tracked!)

### R Scripts (also scattered)

- `analysis.R` - Main analysis (messy, hardcoded paths)
- `data_processing.R` - Data wrangling (poor style, violates immutability)
- `visualization.R` - Plotting code (needs improvement)
- `helper_functions.R` - Utility functions (undocumented, not sourced)

### Other Files

- `IMPORTANT_NOTES_READ_THIS.txt` - Critical information buried in text file
- `project_TODO_list.txt` - Tasks
- `.gitignore` - missing

## 👥 Team Workflow

This is a **team exercise**. Your instructor will assign you to teams of 2-3 people. Each person should work on different parts simultaneously to practice collaborative Git workflows.

### Suggested Division of Work

**Everyone starts together:**

1. One person creates the `.Rproj` file and initializes Git
2. That person makes the initial commit and creates the GitHub repo
3. Add all team members as collaborators
4. Everyone clones the repository

**Then work in parallel on separate branches:**

**Person A**: Fix `analysis.R`

- Create branch `fix-analysis`
- Fix folder structure and file paths
- Improve code style and documentation
- Create pull request when done

**Person B**: Fix `data_processing.R`

- Create branch `fix-data-processing`
- Apply tidyverse principles
- Fix immutability violations
- Create pull request when done

**Person C** (or Person A/B if only 2 people): Fix `visualization.R` and outputs

- Create branch `fix-visualization`
- Improve plot code and organization
- Set up proper `Outputs/Figures/` folder
- Create pull request when done

**Everyone together** (this will create merge conflicts - this is intentional!):

- All team members update the same section of README
- Practice resolving merge conflicts
- Review each other's pull requests
- Merge everything together

## 🎓 Deliverables

After completing the mini-project, **one person per team** posts to [the Day 3 mini-project thread of the forum](https://cuni-sprout.github.io/go/day3-mini/) with:

1. **Repository link** - Your team's public GitHub repository URL

2. **Commit history screenshot** - Showing:
   - Multiple contributors
   - Meaningful commit messages
   - Different branches visible

3. **Pull request process screenshot** - Showing:
   - At least one pull request
   - Code review comments
   - Successful merge

4. **Branching strategy description** - Brief text explaining:
   - What branches you created
   - How you divided the work
   - How you coordinated

5. **Merge conflict resolution** - Screenshot or description of:
   - Where conflicts occurred (likely in README)
   - How you resolved them

## ⏱️ Time Allocation

- **5 minutes**: Download, create project, initialize Git, set up GitHub
- **10 minutes**: Individual work on branches (fix assigned scripts)
- **10 minutes**: Create pull requests, code review, merge
- **5 minutes**: Handle merge conflicts, finalize, prepare deliverables

## 💡 Tips

### Getting Started

**Step 1: Set up the project**

```r
# In RStudio: File > New Project > Existing Directory
# Select the downloaded folder
# This creates the .Rproj file
```

**Step 2: Initialize Git**

```r
usethis::use_git()
```

**Step 3: Create proper .gitignore**

```r
usethis::use_git_ignore(c(
  ".Rproj.user",
  ".Rhistory",
  ".RData",
  ".Ruserdata",
  "*.html",
  "*.png",
  "Data/Processed/*",
  "Outputs/"
))
```

**Step 4: Make initial commit**

- Stage and commit all source files
- Use meaningful message: "Initial commit: Raw project before cleanup"

**Step 5: Create GitHub repository**

```r
usethis::use_github()
```

**Step 6: Add collaborators**

- Go to GitHub repo > Settings > Collaborators
- Add your team members

### Working on Branches

**Create and switch to your branch:**

```r
# Using usethis
usethis::pr_init("fix-analysis")  # or "fix-data-processing", etc.

# Or using RStudio: New Branch button in Git pane
```

**Make your changes, commit frequently:**

- Stage files in Git pane
- Write clear commit messages
- Push regularly

**Create pull request:**

```r
usethis::pr_push()
# This opens your browser to create the PR
```

### Code Review & Merging

- Review each other's pull requests on GitHub
- Leave at least one comment per PR
- Approve when satisfied
- Merge using GitHub interface

### Creating Intentional Merge Conflicts

To practice conflict resolution, **all team members** should:

1. Update the same section of README (e.g., all edit the "About" section)
2. Commit and push from different branches
3. Try to merge - conflicts will occur!
4. Practice resolving them together

### Fixing Day 1 & Day 2 Issues

While your main focus is version control, you should also apply Days 1-2 concepts:

**Project organization:**

- Create proper folder structure
- Move files to appropriate locations
- Use `here::here()` for all paths

**Code quality:**

- Apply consistent naming (`snake_case`)
- Add script structure with headers
- Use pipes and tidyverse functions
- Document functions
- Follow immutability principles

## 🆘 If You Get Stuck

- **Git issues**: Review [Day 3 presentation slides](https://cuni-sprout.github.io/SPROuT-Day3/)
- **Merge conflicts**: Don't panic! They're normal. Read the conflict markers carefully.
- **Team coordination**: Communicate! Use GitHub Issues or team chat.
- **Questions**: Ask in [GitHub Discussions](https://github.com/orgs/CUNI-SPRouT/discussions)

## 📚 Key Git Commands Covered Today

```r
# Initialize Git
usethis::use_git()

# Create GitHub repo
usethis::use_github()

# Working with branches
usethis::pr_init("branch-name")   # Create and switch to branch
usethis::pr_push()                 # Push and create PR
usethis::pr_finish()               # Clean up after merge

# Check status
usethis::git_sitrep()              # Situation report

# Using git directly
gert::git_status()
gert::git_add("file.R")
gert::git_commit("message")
gert::git_push()
```

## 🎯 Learning Outcomes Check

By completing this exercise, you've practiced:

- ✅ Initializing Git on an existing project
- ✅ Creating meaningful commits with good messages
- ✅ Setting up a GitHub remote repository
- ✅ Adding collaborators to a repository
- ✅ Working with branches for parallel development
- ✅ Creating pull requests for code review
- ✅ Reviewing and commenting on pull requests
- ✅ Merging branches on GitHub
- ✅ Resolving merge conflicts
- ✅ Using `{usethis}` helpers for Git workflows
- ✅ Setting up proper `.gitignore` files
- ✅ Applying Days 1-2 concepts while using version control

## 📄 Data

The CSV files (`forest_inventory_data.csv`, `environmental_measurements_backup_old.csv`, `plot_data_processed.csv`) were generated for this exercise.

## 📚 Related Resources

- [SPROuT Day 1](https://github.com/CUNI-SPRouT/SPROuT-Day1): Project organization and structure
- [SPROuT Day 2](https://github.com/CUNI-SPRouT/SPROuT-Day2): Code hygiene and {tidyverse}
- [SPROuT Day 3](https://github.com/CUNI-SPRouT/SPROuT-Day3): Version control
- [Happy Git with R](https://happygitwithr.com/): Comprehensive Git guide for R users
- [GitHub Guides](https://guides.github.com/): Official GitHub documentation
- [usethis documentation](https://usethis.r-lib.org/): R package for project setup

---

Good luck with your collaborative Git adventure! 🚀

**Remember**: Merge conflicts are a *good* thing - they mean multiple people are actively working together!

**Instructor**: Ondřej Mottl  
**Institution**: Department of Botany, Faculty of Science, Charles University  
**Laboratory**: [Laboratory of Quantitative Ecology](https://ondrejmottl.github.io/lab/about_the_lab.html)
