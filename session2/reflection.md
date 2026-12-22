Q1. How do Issues and pull requests together support change control?
An Issue records why a change is needed and what "done" looks like, before any code is written. A pull request then carries the actual change and lets someone review it before it's merged. Together they make sure every change has a reason, a review, and a record linking the two.

Q2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?
The conflict happened because branch-a and branch-b both started from the same commit and changed the same line of the same file in different ways, so Git couldn't tell which version was correct. A team could reduce this by pulling the latest main often, keeping branches short-lived, and communicating when working on the same files.

Q3. What would be lost if people merged straight into main without a pull request?
Without a pull request, changes would go straight into main with no review, so mistakes or bad code could slip in unnoticed. There would also be no discussion or record explaining why the change was made, making it harder to trace problems back to their cause later.