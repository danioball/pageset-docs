# How To for End Users

## Introduction

This task document is focused on getting started with using PageSet. It will cover how to access and use the application with no technical knowledge needed! For the following steps, you can follow along using a personal book or just copy the examples to familiarize yourself with the process.

## Opening the application

To get started, visit Pageset by opening the following link: [danioball.github.io/PageSet](https://danioball.github.io/PageSet/)

Here is a breakdown of the initial appearance of the application.

![PageSet interface with labels for profile management, book addition, tab switching, search, and library](assets/images/application-layout.png)

The following sections will all extend from this initial view.

## Creating a profile

On your first open, PageSet will automatically create a profile called “My reading”.

To create a new profile:

1. Click **New Profile.**

   ![New profile button highlighted](assets/images/new-profile-button.png)

2. Type your profile name in the text box.

   ![New profile dialog with a profile name entered](assets/images/new-profile-dialog.png)

3. Click **Save.** You can confirm that you are on the new profile by checking that the name has been updated next to **Profile.**

   ![Profile selector showing My Library](assets/images/profile-created.png)

4. To change your profile, open the drop down and select any profile.

   ![Profile selector with multiple profiles](assets/images/profile-selector.png)

5. To delete any previous profiles, switch to the profile you want to delete, and click **Delete profile. WARNING:** Deleting a profile will remove all of the books and readings in its library.

   ![Profile selector and Delete profile button connected by an arrow](assets/images/delete-profile.png)

## Adding a book

1. Click **+ Add a book.**

   ![Add a book button highlighted](assets/images/add-book-button.png)

2. Fill in the **Title** and **Author** boxes with the Title and Author of the book you want to add.

   ![Add a book dialog with Dune by Frank Herbert](assets/images/add-book-dialog.png)

3. Click **Save** to add the book to your current profile. The book should appear in the library like so:

   ![Dune appearing in the library](assets/images/book-in-library.png)

4. To change the Title or Author, click **Edit book**, change the **Title** and **Author** fields, and click **Save** again.

5. To delete the book, click **Delete** and **Ok.**

## Logging a reading

1. On a created book in your library, click **+ Log a reading**.

   ![Log a reading button highlighted on a book](assets/images/log-reading-button.png)

2. Select a start date by clicking the **Start date** calendar drop down, and choosing a day on the calendar. You can also type in a date in the MM/DD/YYYY format.

   ![Start date calendar in the Log a reading dialog](assets/images/reading-start-date.png)

3. To add an end date, repeat the same process in the **End date** calendar drop down. Without an end date, a reading will remain “in progress” and will not show up in statistics.

4. To add a rating, click the **Rating** drop down and select the number of stars you want from 1 to 5.

   ![Rating dropdown with one to five stars](assets/images/reading-rating.png)

5. To add notes, type them straight into the **Notes** box.

6. Click **Save** to log the reading.

   ![Save button highlighted in the reading dialog](assets/images/save-reading.png)

   You should be able to see your log appear in library as such:

   ![Saved reading appearing in the book reading history](assets/images/reading-history.png)

7. You can edit or delete the log by clicking **Edit reading** or **Delete reading**, respectively.

## Viewing your statistics

To see statistics for your reading, your profile must have at least one **completed** reading (with an end date selected).

To follow along with the statistics of the following steps, download the following profile and follow the [Importing a profile section](end-user-how-to.md?id=importing).

**PROFILE**: [PROFILE.json](https://drive.google.com/file/d/1h4LApLY6ZNN30Mcf_Fa1kYWr-sIqbZKL/view?usp=sharing)

1. Click **Reading trends** to open the statistics window.

   ![Reading trends tab highlighted](assets/images/reading-trends-tab.png)

2. To select the time frame of the statistics, change the dates in the **From** and **Through** selections. If you want the stats for all of your readings, select **All time**.

   ![From, Through, and All time filters highlighted](assets/images/statistics-date-range.png)

Statistics are broken into **5** sections:

- **Completed readings**: the number of readings you have

- **Average rating**: all of the ratings divided by the total completed readings (See the [glossary definition of average rating](glossary.md?id=average-rating) for how unrated readings are handled.)

- **Average days per reading**: the total time spent reading divided by the total completed readings

- **Authors by average rating**: combines completed readings and average rating for each **specific author.**

  ![Frank Herbert author statistics with an annotated average rating example](assets/images/author-statistics.png)

  For example, Frank Herbert has 2 logged readings: Dune and Dune Messiah. Both received a 5, so the average rating is 5!

- **Reading over time**: divides completed reads into the months that they were completed in.

  ![February 2026 reading total with an annotated example](assets/images/monthly-statistics.png)

  February of 2026 had 3 books completed: The Wind’s Twelve Quarters, Fight Club, and Fahrenheit 451.

## Exporting and importing profiles

Profiles can only be imported from previously exported files. Do **not** attempt to create a new profile outside of **PageSet**.

### Exporting

1. Scroll to the bottom of the page and click **Export profile**. A download should start on the top right of your web browser. The file should be named pageset-**\[The Name of Your Profile\]**-**\[The Date\]**.json

   ![Exported profile JSON in browser downloads](assets/images/export-download.png)

   The file should appear in your **Downloads** folder. From here, you can send it to any other device and import it to have your library anywhere!

   **IMPORTANT: Protect this JSON file!** If you delete the profile on the browser, this JSON file will be the only source of the data in the library. Make sure you know where this file is at all times and that you don’t accidentally delete it when transferring files.

### Importing

1. At the bottom of the page, click **Import profile**. Your file manager  should open.

2. Find the PageSet file that you want to import in your file directory and click **Open** to import it.

   ![File picker selecting a PageSet profile JSON](assets/images/import-file-picker.png)

   You should see a message box at the bottom which states: “Imported **X** books into ‘**\[Profile Name\]’.**” like so:

   ![Message confirming that books were imported into a profile](assets/images/import-confirmation.png)

3. Click on the imported **Profile** in the selection drop down to switch to the imported profile. The name should reflect the file name from the JSON as well as the name of the pop up message that appears after the previous step.

   ![Imported profile available in the profile selector](assets/images/imported-profile-selector.png)

## Closing Statement

You are now ready to fully use PageSet! If you’re a developer looking to add some of your own implementation or just curious about how the program works, see the [Instructions for Developers](developer-how-to.md).

## Related pages

See the [FAQ](faq.md) for common problems, the [Glossary](glossary.md) for definitions, and the [End User Overview](end-user-overview.md) for background.
