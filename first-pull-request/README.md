# Open and update a first pull request

Use GitHub to propose a small sample change, then update the same pull request
with a second commit. You will learn to check the base branch, topic branch,
diff and test evidence before asking for review.

Allow about 25 minutes. You need a browser, a GitHub account and a disposable
repository you own or a training repository your facilitator approved. Use
sample text throughout. This exercise uses GitHub's web interface. Start with
the [local Git exercise](../git-fundamentals/README.md) if you want to practice
commits in a shell first.

## Make a change on a topic branch

1. Create a practice repository with **Add a README file** enabled, or open
   the training repository. In **Code**, note the default branch. This guide
   uses `main` as the example.
2. From the branch menu, create `practice-note` based on the default branch.
   If that name already exists in a shared training repo, use a unique branch
   name approved by your facilitator. Check the branch menu before editing.
3. Open `README.md` on your topic branch and select the edit pencil. Append
   `- check the starter in a narrow window` under a new `## Practice checklist`
   heading. Use the **Preview** tab to verify that the text appears as a list
   item under the heading. Commit the edit to the topic branch.

## Open the pull request

1. Select **Compare & pull request** if offered. You can also open **Pull
   requests**, select **New pull request**, and choose the same two branches.
2. Set **base** to the default branch and **compare** to your topic branch.
   In the diff, check that the README contains your heading and list item.
3. Use a short title such as `add a practice checklist`. In the description,
   explain the change and how you checked it. A sample description follows.

   > add a sample checklist to the readme. checked the heading and list in
   > github’s markdown preview.

4. Open the pull request and keep its URL. Confirm the branch names and open
   **Files changed** to check the diff again. A real contribution follows
   the [project’s review instructions](https://github.com/scoifa/.github/blob/HEAD/CONTRIBUTING.md#submit-changes).

## Revise the same pull request

Rehearse a reviewer asking how to check the page without a mouse. Return to
**Code**, select the same topic branch, edit `README.md`,
and add `- use tab and enter to activate the link` below the first item.
Preview and commit to that branch. Return to the original PR URL. Its
**Commits** tab should show both commits and **Files changed** should show
both list items. In a real review, reply to the reviewer with what you
changed and how you checked it.

## Clean up

For a practice PR, select **Close pull request**. Check for the **Closed**
status. Delete the topic branch if you own it or your facilitator approves.
Keep your practice repository for another round or remove it when finished.
In a shared training repository, leave other branches and PRs in place.

## Further reading

- [Create a pull request](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-a-pull-request)
- [Edit files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-files/editing-files)
- [Close a pull request](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/closing-a-pull-request)
