# CS719 Interview 1 - Practice Questions

## Q7: Button Swap

The existing Svelte page has three buttons. Each button has a letter, which is linked to one of the elements in the letters array.

Your task is to implement functionality to swap the positions of letters in the array. The user should be able to click on two buttons to swap their letters.

In addition, the first button the user clicks should highlight itself in red before the swap takes place.

![](spec/q7-first-click.png)

![](spec/q7-second-click.png)


## Q8: Addition Calculator

The existing Svelte has an addition equation, with input fields for the two numbers being added. Currently, the page does not add the two numbers together.

Your task is to implement this calculation. Whenever the user edits either input field, the page should add the two numbers again and display the result.

![](spec/q8-valid.png)

You should also include some error handling. If either number is invalid, then the result should appear blank. You may find the `parseInt()` and `isNaN()` functions helpful for this step.

![](spec/q8-invalid.png)
