---
title: "Using the Built-in Copilot Planning Agent"
teaching: 30
exercises: 15
---

:::::::::::::::::::::::::::::::::::::: questions 

- How can I use the planning agent to structure software development before implementation?
- How can a structured plan keep AI-assisted implementation aligned with requirements?

::::::::::::::::::::::::::::::::::::::::::::::::

::::::::::::::::::::::::::::::::::::: objectives

- Use the built-in planning agent to create and refine a structured implementation plan.
- Implement a basic Python application incrementally from the reviewed plan.
- Review and improve AI-generated code.
- Apply appropriate verification steps to confirm that the implementation meets the requirements.

::::::::::::::::::::::::::::::::::::::::::::::::

In this episode, we'll move beyond simple code generation to adopt a more structured planning approach.
Rather than asking Copilot to build our entire application at once, we'll the Copilot's built-in planning agent to plan our work in detail before moving to implementation.
This keeps us (not the AI tool) at the center of decision-making, with Copilot serving as an assistant.


## Using the Built-in Plan Agent

:::::::::::::::::::::::::::::::::::::::::::::::: instructor

## Who's used the built-in Plan agent before?

:::::::::::::::::::::::::::::::::::::::::::::::::::::::::::


### Creating a Plan

Instead of "one-shotting" the development of code using an AI coding tool, 
we've discussed that a better approach is to plan and implement our code in a step-wise, 
incremental fashion.
So how should we go about this?

One way would be to use the built-in VSCode planning capability that helps developers break down tasks into clear and actionable steps before writing code.
Instead of jumping straight into implementation, it researches the requested task, analyses any existing project code in read-only mode, and generates structured step-based plans for features or for other code modification activities.
In short, it aims to guide users through a thoughtful planning phase prior to coding to reduce errors and encourage better design and implementation decisions.

Let's try it out now.

1. Select `Local` from the `Set Session Target` dropdown.
1. Enter the following into the chat (note here we're using a Copilot directive `/plan` to specify we don't want to change anything in the repo except to make a plan):

   /plan create a command line tool written in Python that reads in a single CSV data file path passed as a single argument, and creates graphical plots saved as PNG images in an `output` directory to visualise the mean, minimum, maximum and standard deviation across each column. The tool must use Numpy for statistical analysis and Matplotlib for generating the plots. Use the existing virtual environment in`venv`for managing dependencies with pip, and create a requirements.txt file to hold the dependencies.

1. Press `Enter`.
1. Answer any clarifying questions from the planning agent, e.g. (yours may differ):
   - How to select the CSV file to process: select "Provide file on the command line"
   - How should the four statistics be plotted: select "One dashboard PNG"
   - Which standard deviation convention should the tool use: "Population"
1. Observe the step-by-step reasoning and actions undertaken by the agent, and review and approve any requests to run commands as part of this process.
1. When the planning agent concludes, select `Agent` from the set target dropdown, and enter `Save plan as PLAN.md in repository root directory` into the chat and press enter
1. Open the `PLAN.md` file that has appeared in the repository root directory

You should find you end up with something similar to this,
although the content will likely differ:

```markdown
## Plan: CSV Statistics Plotter

Build a Python CLI that accepts a single CSV file path as its positional argument, calculates per-column statistics with NumPy, and saves a combined Matplotlib plot as a PNG in the `output/` directory.

**Steps**
1. Add a CLI with a positional CSV file path. Validate the headerless numeric CSV and report useful errors for invalid input.
2. Calculate column-wise mean, minimum, maximum, and population standard deviation (`ddof=0`).
3. Plot all four statistics against 1-based column labels in one PNG. Save it as `output/<csv-stem>-summary.png`, creating `output/` as needed. Do not modify files in `data/`.
4. Add `requirements.txt` with NumPy 2.5.4 and Matplotlib 3.11.2, matching the existing venv.
5. Add focused `unittest` coverage for the statistics, input validation, and PNG generation.

**Relevant files**
- [`.github/copilot-instructions.md`](.github/copilot-instructions.md) — Python style and read-only data/output rules.
- New [`analyze_inflammation.py`](analyze_inflammation.py), [`requirements.txt`](requirements.txt), and [`tests/test_analyze_inflammation.py`](tests/test_analyze_inflammation.py).

**Verification**
1. Activate the existing environment and install with `python -m pip install -r requirements.txt`.
2. Run `python -m unittest discover -s tests`.
3. Run `python analyze_inflammation.py data/inflammation-01.csv`; check `output/inflammation-01-summary.png` and confirm the input data remains unchanged.

**Decisions**
- Require an explicit CSV filename because `data/` contains multiple CSVs.
- Generate one combined PNG; print statistics without creating an extra data artifact.
- Leave `.gitignore` unchanged.
```

These generated plans tend to follow a structure that includes steps, relevant files, verification procedures, decisions made and any other further considerations.

This now provides us with a planning document which we are able to review and amend as we wish.
This is very reasonable approach:

- Importantly, we are now moving from **ad-hoc** development to **intentional** development,
which forces us to consider ways forward and make decisions and capture these within a defined plan that we validate and refine before moving to implementation.
- We may extend this plan with other sections and further detail as needed.
- It has created a concrete document we can discuss and refine with colleagues before we proceed.
- It also provides a "checkpoint": if the implementation is unsatisfactory we can remove the implementation, amend the plan, and ask Copilot to create the implementation again.

:::::::::::::::::::::::::::::::::::::: challenge

## Solo Exercise: Review!

10 mins.

As we know, we should always review the output from generative AI.
So with a skeptical mindset:

- Carefully review the generated plan and ensure it complies with the initial prompt.
- Does the plan match what we want from this tool?
- Refine the plan as needed.
- Ensure that a README.md file is created to hold instructions on how to install the prerequisites in a virtual environment and run the tool. If there isn't, add a new line about it to the `relevant files` section.

When you've finished, add your thoughts about how well the built-in planning agent performed this task into the shared document,
noting what it did well and what it could have done better.

::::::::::::::::::::::::::::::::::::::::::::::::


### Enacting the Plan

Once we're happy with our plan, we may proceed with implementation either by selecting the 'Start implementation' option in the chat if it appears,
or by selecting the plan file in the chat context and entering something like the following in the chat with the `Agent` mode enabled:

```
Implement the plan
```

The built-in agent mode will then create an implementation based on the plan.
You'll need to review and approve various actions the agent needs to take in order to follow the plan.
If the agent seems to pause for too long, look for anything it wants you to select from the search dropdown at the top of the VSCode window.

:::::::::::::::::::::::::::::::::::::::: callout

## What About Adding the Plan to Version Control?

You may rightly ask whether this plan should be committed to Git before we do the implementation,
and ordinarily, that is strongly recommended.
Doing so means that if there's an issue with the implementation, or the repo in some way following the implementation step,
we can easily revert the repo back to its state where we only had the plan and try again.

However, we've omitted this step here for training expediency,
and since knowledge of version control is not a strict prerequisite for the course.

::::::::::::::::::::::::::::::::::::::::::::::::

:::::::::::::::::::::::::::::::::::::: challenge

## How did it do?

5 mins.

Run the tool on the command line, following the instructions in the README.md.
Does it work as specified?
Does it operate as you intended?
For example (your command many differ):

```bash
python analyze_inflammation.py data/inflammation-01.csv
```

Add your thoughts to the shared document.

::::::::::::::::::::::::::::::::::::::::::::::::


## Summary

In this episode we've used Copilot's built-in planning agent to turn a development request into a structured implementation plan before any code was changed.
The plan identifies incremental steps, relevant files, implementation decisions, and verification actions, giving ourselves (or us as a team) a concrete artifact to review and refine.

We also saw that the plan is not an instruction to accept the AI's output automatically.
Developer judgment remains essential: we review the plan against the requirements, adjust it where necessary, and control when implementation and repository changes begin.
Once the implementation is complete, we verify the tool from the documented setup instructions and check that it behaves as specified.

This workflow makes AI-assisted development more deliberate and reviewable.
Planning first creates a clear checkpoint before implementation, while version control and careful testing provide additional ways to assess, improve, or repeat the work.

::::::::::::::::::::::::::::::::::::: keypoints 

- Use the planning agent to create structured plans before implementation.
- Break plans into explicit steps, relevant files, decisions, verification steps, and other considerations.
- Review and refine plans before implementation, and approve agent actions before they affect the repository.
- Save plans as versioned project artifacts that the team can discuss and reuse.
- Keep developer judgment central to the planning process.

::::::::::::::::::::::::::::::::::::::::::::::::
