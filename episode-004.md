# Implementation 1: Paste an Image into Canvas

It is time to start implementing okoze.

This is the first implementation episode of the series.

The goal is deliberately small: display a Canvas and paste an image from the clipboard onto it.

## Feature to Implement

> Display a Canvas in the browser and paste an image from the clipboard onto the Canvas.

This is intentionally only one line.

As described in the previous episodes, I write down what I am going to implement before I start coding.

## Test Cases

The test cases for this episode are:

- The web application can be opened in a browser.
- A Canvas is displayed.
- An image copied to the clipboard can be pasted onto the Canvas.
- The pasted image appears at the mouse position.

These are the goals for this episode.

The purpose of the implementation is to make these test cases go from **Red to Green**.

## Starting Point

The code at the beginning of this episode is tagged as:

`episode-001`

The source code can be found in the
[okoze-pre repository](https://github.com/kepaxy/okoze-pre/tree/episode-001).

At this point the application is only a minimal web application.

There is no drawing library or framework.

I am using the browser's native Canvas API.

## Implementation

The first step is to display a Canvas.

Then I add the code necessary to receive an image from the clipboard.

When an image is pasted, I create an image object and draw it onto the Canvas.

I also record the mouse position so that the pasted image can be placed there.

The implementation is intentionally simple.

I am not trying to solve all possible clipboard or image-handling problems at this stage.

The purpose is simply to make the test cases pass.

## Result

The test cases are now Green.

The browser can display the Canvas, and an image copied to the clipboard can be pasted onto it at the mouse position.

The implementation is still very small.

That is exactly what I want at this stage.

## What I Learned

This was a very small implementation, but it gave me a working environment for the next step.

More importantly, I now have a concrete starting point for the puzzle application.

The next step will be to draw a 9×9 Sudoku grid on the Canvas.

## Source Code

The code for this stage is available at:

[episode-001](https://github.com/kepaxy/okoze-pre/tree/episode-001)