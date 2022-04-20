When creating and merging branches, stick to the following schema:

![branch_flow](https://user-images.githubusercontent.com/57368067/164112191-68354083-f427-483f-8e0b-70388bc4b1e2.png)

What each branch signifies:

- **MAIN (MASTER in the image):** Where the latest release of the software is located, which show every file used for production.
- **DEVELOP:** Where the latest release of the software in the testing environment is located. When all changes are reviewed and approved, this branch can be merged into "MAIN".
- **FEATURE:** Derives from the "DEVELOP" branch, and is created when a new feature needs to be added, but goes through the code review and approval process. After having merged this "FEATURE" branch into the develop branch, it can be safely removed to keep an order.
- **HOTFIX:** Used to quickly make a fix in order to skip the "DEVELOP" branch all together, usually applied when a change is critical to be made. Merge can be made directly to the "MAIN" branch itself.