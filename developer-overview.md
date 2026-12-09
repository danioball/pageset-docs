# Conceptual Overview for Developers

**PageSet** is a GitHub page which users can use to track books and log each time they read them. PageSet relies on a local storage to work independently for each user’s profile.

## Motivation

PageSet exists purely as a tracker for reading independently. Many apps focus on the socialization of hobbies by allowing users to interact with each other and see other’s reviews. To be clear, PageSet is **not a social media**. Instead, PageSet prioritizes users logging their readings independently, which they can later use to interact with other people in person or elsewhere online.

To achieve this goal, PageSet focuses on three ideas:

- **Easy Read Logging** with intuitive buttons and actions

- **Clean Library Management** with concise and helpful visuals

- **Clear Trend Analysis** with simple data and results

These documents familiarize developers with the features of the system so they can add their own functionality or metrics to track.

## Prerequisite Knowledge

PageSet was created with basic JavaScript, HTML, and CSS.

Although these documents will run through the internals of the app, they do **not** teach fundamental programming concepts. It is expected that developers come in with *some* skills in the following areas:

- Web Development (HTML + JavaScript)

- Object Oriented Programming

- UI/UX

## User View

The application opens initially on the library page. This is where users can add their books and log reads. They can also search through the books that they have added, export their profiles, and import profiles they have previously exported.

![PageSet library view](assets/images/library-overview.png)

A second tab allows the users to view their reading trends. This page is slightly less interactive, allowing users to see how many readings they have done, average rating, and average days per reading, alongside more statistics in graphs. The one action users can take is selecting a time period for the trend to reflect or select all time to show **every** reading.

![PageSet reading trends view](assets/images/reading-trends-overview.png)

## Structure

As previously mentioned, PageSet is hosted simply as a GitHub page. This design is intended to lower the bar for user entry and allow anyone to get involved quickly. The structure of the code is similarly straightforward.

The code is divided into **three** files.

**An HTML file** where the main structure of the page is hosted. The code in this file manages what static text appears on the page, connects visual designs from styles, and connects to the app.

**A CSS file** where all of the style decisions are stored. This file controls the selectors which contains information about font, font size, coloring, spacing, and more.

**A JavaScript file** where all of the system functionality lives. All functions and program states are maintained here, ranging from the button handlers and user inputs to calculating statistics and displaying results.

## Key Functionality

**Books** are represented as JavaScript objects which contain:

- id: a randomly generated UUID, this distinguishes books with the same names and titles

- title: the title of the book

- author: the author of the book

- reads: an array of reads for that respective book

**Reads** are represented as JavaScript objects which contain:

- id: a randomly generated UUID

- startDate: a string representing when the read was started as “YYYY-MM-DD”

- endDate: a string representing when the read was completed as “YYYY-MM-DD”

- rating: an integer from 1-5 representing the rating of the book

- notes: a string representing any notes the user left for that specific read

### When Exporting

- Uses `JSON.stringify` to convert the profile with the array of books into JSON text

- Creates a Blob to hold the text as downloadable data.

- Creates a URL for that downloadable data and automatically “clicks” the link to download on the user’s device.

## Limitations

**User input is absolute**, meaning that users can decide what to name their books and authors. There are no checks for if the book is real or if the author actually wrote that specific book. Likewise, logging the amount of time it takes is not controlled. A user who wants to “cheat” their reading log and make it seem like they are reading an impossible amount of books in a specific time span can do as they please. Unlike social media platforms, the profile information is not public, and an incorrect log will only affect the user who decides to input it incorrectly.

**Importing follows exporting**. To import any profile, a user must have exported a previous profile. A JSON file created by hand will not pass the validation check because it will miss the specific IDs that were created for each book in a profile. Without this check, importing profiles would lead to duplicate books and broken statistics.

## Related pages

Continue with the [Developer How To](developer-how-to.md). For the interface walkthrough, see the [End User How To](end-user-how-to.md). Definitions are in the [Glossary](glossary.md).
