# Par ∇ · Gradient Golf

[Play the five-hole course](https://tide-putt-rm728.vigilantflea3.chatgpt.site/par-gradient.html)

Choose a learning rate and putt. The ball follows gradient descent across a contour map. Every putt reaches the cup, and the fewest total steps wins.

Try **0.60** on the first hole, then retry with **1.00**. The gradient of the circular bowl equals the ball’s displacement, so a rate of 1 takes it straight to the minimum. See what changes in the narrow valley.

Each step starts with the selected rate and halves it until the loss drops sufficiently (Armijo backtracking). A landing within 0.075 units of the origin counts.

## Run locally

Open `index.html` in a browser. All the HTML, CSS and JavaScript are in that file. No build or dependencies required.
