# Motivation and Plan

## Why am I starting this series?

A few years ago, I started a Zenn series about developing a puzzle application called **okoze**.

The idea was simple: take a photograph of a puzzle printed on paper, convert it into digital data, and solve it on a computer.

I published several articles, but eventually the series stopped.

Now I would like to start it again.

However, this time I want to try something slightly different.

The main purpose of this project is **not to develop okoze as quickly as possible**.

The main purpose is to write about software development.

okoze is the subject I have chosen for that purpose.

I have been developing software for many years, but software development has changed considerably over that time. In particular, AI can now write a large part of the actual code.

I would like to explore what it is like to develop software in this environment, while recording my thoughts, decisions, experiments, failures, and successes.

---

## Why okoze?

I actually want to use okoze myself.

There are many pencil puzzles that I enjoy solving on paper. It would be convenient if I could take a photograph of a puzzle, convert it into digital form, and continue solving it on a computer.

I also want okoze to become more than a single-purpose puzzle application.

The long-term idea is to build a small puzzle framework and add different logical puzzles as plugins.

For example, the application itself could provide common functions such as:

* displaying and editing puzzle data
* drawing the puzzle
* saving and loading puzzles
* common user-interface functions

while individual puzzle types could be implemented as plugins.

This is an interesting software-development problem in its own right.

But there is no particular reason to finish it quickly.

In fact, I deliberately want to develop it slowly.

---

## "30 days" does not mean 30 consecutive days

The original idea was something like:

> **Build an application in 30 days.**

I still like this idea, but I now have a slightly different interpretation of it.

I do not intend to spend 30 consecutive days developing okoze.

I have other open-source projects, and I want to continue working on them as well.

My current plan is to spend roughly one day a week on okoze-related work and write one article each week.

If this continues for about a year, there will be around 50 episodes.

The actual development time may be only about 30 days in total.

So the plan is roughly:

```text
about 30 days of actual development
        ↓
about 50 weekly episodes
        ↓
about one year
        ↓
okoze v1
```

The slow pace is intentional.

---

## The development process is part of the subject

This series will not simply show the finished code.

I want to record how I arrive at the code.

The articles may cover:

* development methods
* design decisions
* implementation
* experiments
* debugging
* refactoring
* tools
* failures
* unnecessary detours
* and sometimes completely unrelated stories

In particular, I want to record **why** I chose a particular design, what alternatives I considered, and what happened after I implemented it.

Sometimes the design may turn out to be wrong.

That is fine.

Changing the design after discovering a problem is part of software development, and I want to record that process too.

---

## A small development habit

I have developed my own way of working over many years.

For example, before implementing a feature, I write down its specification in a very small form.

It can be just one line.

I also write down the test cases that will tell me whether the feature is complete.

This does not have to be a formal document. At this stage, a notebook or a piece of paper is enough.

I have found this to be a low-stress way of developing software.

This is not intended to be a universal software-development methodology. Developers working in an organization will normally have to follow their organization's processes.

This series is mainly for individual developers, small teams with relatively loose processes, and beginner or intermediate programmers who are looking for simple ways to improve their own development process.

I will explain these ideas when they become relevant, but more importantly, I will **use them throughout this series**.

---

## What will I write about?

I roughly divide the articles into four categories.

### Development methods

For example:

* test-first development
* quality management
* debugging
* coding style
* working with AI
* and other aspects of the development process

### Design

For example:

* design alternatives
* comparison of alternatives
* experiments
* analysis
* why I selected one design over another
* reasons for changing a design later

### Implementation

Implementation articles will normally begin with something like:

> **Feature to implement:** one major item

followed by:

> **Test cases:** one line for each case

The goal of the episode is to make those tests go from **Red to Green** and to complete some part of the feature.

I may or may not succeed within the time available.

The code produced in each stage will be available in the repository, with Git tags used as milestones.

### Miscellaneous

Not everything needs to be about programming.

I may write about past development experiences, things I happen to think about while developing, or simply take a detour when something interesting comes up.

---

## This is an experiment

I do not know exactly where this project will go.

That is intentional.

I have a rough goal for okoze v1, but I do not want to design the entire application before writing the first line of code.

I will make a small design, implement it, learn something, and then decide what to do next.

The same applies to this series.

The format of the series may change as I learn what works.

For now, the plan is simple:

> **Develop a little. Think a lot. Write about it. Repeat.**

Let's see where this takes us.

## Repository

The source code is available in the
[okoze-pre repository](https://github.com/kepaxy/okoze-pre).
