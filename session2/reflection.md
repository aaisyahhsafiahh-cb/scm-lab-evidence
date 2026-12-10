# Session 2 Reflection



### 1. How do Issues and pull requests work together to support change control?



Issues and pull requests work together by providing a clear record of why a change is needed and how it is implemented. An Issue describes the problem or requested change, while a pull request proposes the actual changes for review before merging. Linking the pull request to its Issue also makes it easier to track the progress and history of the change. This helps ensure that changes are properly documented and reviewed instead of being made directly to the main branch.



### 2. Why did the conflict in Part 4 happen, and how could a team reduce such conflicts?



The conflict happened because both branches modified the same line in `conflict-demo.md` with different deployment targets. Branch A changed it to staging, while Branch B changed it to production, so Git could not automatically decide which version to keep. A team can reduce similar conflicts by communicating regularly, dividing tasks clearly, pulling the latest changes before starting work, and coordinating when modifying shared files.



### 3. What would be lost if people merged straight into main without a pull request?



Merging directly into the main branch without a pull request would reduce opportunities for reviewing and discussing changes before they are included. Mistakes or incomplete changes might go unnoticed because there would be no proper review process. It would also make it harder to track who proposed a change, why it was made, and what feedback was given. As a result, the project would have weaker change control and less traceability.

