# Plan Data Checker

Find duplicate rows, wrong rates and missing months in a cost plan.

![Screenshot of the app](docs/screenshot.png)

**All the data is made up.** No employer data is used anywhere.

## Problem

A plan gets put together from many files. One old rate, one row pasted twice or one extra zero can overstate the whole thing, and it's usually found late.

## Why I built it

Checking rows by eye is slow and easy to get wrong. I wanted the boring checks done first, so people can spend their time on the odd ones.

## Live demo

[Open the app](https://abishekrajeshh.github.io/plan-data-checker/)

## What it does

- Checks each row against a rate card and a list of cost centers.
- Offers a fix when the right answer is clear, and lets you say no.
- Lists the rest as questions for a person.
- Shows the total before and after, and downloads every row with notes.

## How to run

Download the folder and open `index.html` in a browser. There is nothing to install. The page loads its font from Google Fonts. What you type stays in the browser tab and is gone when you close it.

## What I learned

- Not every error should be fixed by a tool. A duplicate is clear. A missing month isn't.
- Keep the original amount next to the fixed one, or nobody can check the work.
