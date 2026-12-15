# Glossary

## Average days per reading

The average length of completed readings for the selected range. The start date and end date both count towards duration (i.e. a reading from December 1st to December 4th takes 4 days).

## Average rating

The mean rating of all completed readings which are rated within the selected date range.

## Book

An entry in a profile’s library representing a book that the user owns or has read. Contains a title, author, and reading history. Note that a **book** is not the same as a **reading**.

## End date

The date a reading was completed. Leaving this field blank marks a reading as **in progress.** An end date must be on or after a start date.

## Export

The process of downloading a profile as a JSON file containing all of the books and readings. An export works as a backup and a way to transfer profiles to other devices.

## Import

The process of loading a JSON file that was previously exported as a profile on the current browser. Importing creates a separate profile, meaning it won’t overwrite or replace anything on the current instance, even if profiles share the same name.

## In progress

A status for a reading with a start date but no end date. These readings will **not** contribute to reading trends.

## JavaScript

The programming language used to implement PageSet’s behavior. The file `app.js` handles all profile management, reading records, data storage, and statistics.

## JSON (JavaScript Object Notation)

A text format for storing structured data. PageSet uses JSON files for exporting and importing. You’ll know a file on your computer is a JSON file if it has the `.json` indicator.

## Library

The collection of books that are in a profile. The library appears in the first page of PageSet and displays all of the book controls for filtering and logging readings.

## Notes

Optional text that you can include with an individual reading. Separate readings of the same book will have different notes.

## Profile

A named collection of books and their reading histories. Each profile has its own library and reading statistics. PageSet automatically creates a profile named **My reading** on first use.

## Rating

Optional score from one to five stars assigned to a reading. Ratings belong to individual readings, so a user can rate the same book differently on a later rereading. A reading with no rating will not count for the average rating trend.

## Reading

A reading record with a start date, end date, rating, and notes. If a reading has an end date, it is counted as a **completed reading** and will contribute to reading trends. Note that a **reading** is not the same as a **book**.

## Reading history

The collection of readings associated with a book. It preserves the dates, ratings, and notes for each reading, including rereadings.

## Reading trends

The view that displays completed reading counts, average ratings, average reading durations, author statistics, and monthly reading totals. Date filters select readings by their end dates.

## Start date

The date a reading began. Every reading requires a start date. PageSet stores this value in `YYYY-MM-DD` format, such as `2026-11-01`.

## Related pages

See the [End User How To](end-user-how-to.md) for using PageSet and the [Developer Overview](developer-overview.md) for its implementation.
