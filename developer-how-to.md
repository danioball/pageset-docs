# How To for Developers

## Introduction

This task document is focused on getting started on developing features on your own copy of the PageSet application. The following steps will require a GitHub account, Git, Python 3, and your browser, of course.

## Setting up Visual Studio Code

1. If you don’t already have it, install Visual Studio Code (VSCode) from [https://code.visualstudio.com/](https://code.visualstudio.com/).

2. Open VSCode. The screen should look something like this:

   ![Visual Studio Code start screen](assets/images/vscode-start-screen.png)

3. On the top right corner, select the bottom panel button to open the **terminal**.

   ![Visual Studio Code bottom panel button highlighted](assets/images/vscode-terminal-button.png)

4. In the terminal, check that you have Git and Python 3 installed by typing the following commands in the terminal. On Windows, use `py -3` instead of `python3`.

   ```sh
   git --version
   ```

   ```sh
   python3 --version
   ```

   ![Terminal displaying Git and Python version numbers](assets/images/git-python-versions.png)

5. If either command does **not** print a version number, download and install Git or Python 3 before continuing to the next steps.

## Forking the repository

1. Open [github.com/danioball/PageSet](http://github.com/danioball/PageSet). Ensure that you are signed in on your GitHub account.

2. Click **Fork** and follow the instructions to create a fork with you as the owner.

   ![Fork button highlighted on the PageSet repository](assets/images/github-fork-button.png)

3. Within your fork, click **Code -\> HTTPS** and copy the URL to your clipboard.

   ![GitHub Code menu with HTTPS clone URL highlighted](assets/images/github-clone-url.png)

4. In your VSCode terminal that you opened in the [previous section](developer-how-to.md?id=setting-up-visual-studio-code), type `git clone` followed by the URL that you copied. The codebase should appear in your files!

## Browsing the files and running a local instance

1. At the top of VSCode, select **File \> Open Folder** and open the **PageSet** clone from your file system.

2. On the left, double click each of the files to open them. You should have a tab from `index.html`, `app.js`, and `styles.css`. You can ignore the README for now.

   ![PageSet files open in Visual Studio Code](assets/images/vscode-project-files.png)

3. In the VSCode terminal, run this command to open a local instance of PageSet.

   ```sh
   python3 -m http.server 8000 --bind 127.0.0.1
   ```

   ![Terminal running the Python local HTTP server](assets/images/local-server-command.png)

4. In your browser, open [http://localhost:8000/](http://localhost:8000/). You should see an instance of PageSet appear.

5. Interact with the program! Try creating a profile, adding a book or two, and logging some readings. If you need help interacting with the program, see the [Instructions for Users section](end-user-how-to.md).

6. Refresh the page. Your created profile and interactions should still appear. If you look at the terminal again, you’ll see a message for the refresh request.

   ![Terminal displaying local page requests](assets/images/local-server-requests.png)

7. Open **app.js** and take a look at the **summarize()** function. This method calculates all of the stats that appear in **Reading trends**. Notice the variables **finished**, **rated**, and **authors** where we pull and filter all of the information from the books.

8. Find **renderTrends()** in the same file. This method is where the number stats become cards on the page. We will interact with these two methods to add features in the [next section](developer-how-to.md?id=adding-features).

## Adding features

### Using existing functions

This section will show you how to change the **rating** feature to allow ratings from **1-10** instead of **1-5**. The scale has to change in **four** places: the menu selection, import validation, logged readings, and most importantly, the reading trends.

For the following steps, ensure you are in the **function**, not a call to the method by looking for the `function` keyword before the function name.

1. Open **app.js** and find **editRead()**. Change the array from **\[1, 2, 3, 4, 5\]** to include the numbers **\[6, 7, 8, 9, 10\]**. This change will allow users to log readings with ratings 1-10.

   ![editRead function with the rating array highlighted](assets/images/editread-rating-scale.png)

2. Find **validateProfile()** and change **read.rating \> 5** to be **read.rating \> 10**. This ensures that imported profiles only have ratings less than or equal to 10.

   ![validateProfile function with the rating limit highlighted](assets/images/validateprofile-rating-limit.png)

3. Find **readingEntryHTML()** and change **out of 5 stars** to be **out of 10 stars** in **ratingLabel**. This will change the text that appears in the library logs.

   ![readingEntryHTML function displaying the rating label](assets/images/reading-entry-rating-label.png)

4. Find **renderTrends()** and change both instances of **‘ / 5’** to be **‘ / 10’**. It appears **twice**, so ensure you change both of them.

   ![renderTrends average rating denominator changed to ten](assets/images/trends-rating-scale.png)

   ![Author rating denominator changed to ten](assets/images/author-rating-scale.png)

5. Save your changes in **app.js** and open up [http://localhost:8000/](http://localhost:8000/) again. Use **cmd + shift + r** (Mac) or **ctrl + shift + r** (Windows/Linux) to hard refresh the webpage and see the new changes.

   You should be able to now rate readings with 10 stars!

   ![Reading dialog with ratings up to ten stars](assets/images/ten-star-rating.png)

## Closing statement

You have now successfully forked the repository and added a new feature.

To see these changes on your own GitHub page (without using python to run a local instance):

1. Visit **Settings -\> Pages** on your fork

2. Select **main** for the origin code.

3. **Push** your changes and see the page displayed on your own version at:

   `https://YOUR_GITHUB_USERNAME.github.io/PageSet/`

   Remember that any changes you make to your private instance may not work with the original PageSet or other forks. Sanitizing imported profiles (with the validation function) allows you to ensure that no strange exports fail in your system.

## Related pages

See the [Developer Overview](developer-overview.md) for the application structure and the [Glossary](glossary.md) for definitions.
