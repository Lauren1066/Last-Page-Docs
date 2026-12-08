# Last Page Bot: Member Commands

Here is a guide to the commands available in the server and how to use them. Just type the command and fill out the options it asks for. Required options must be filled in, but you can skip anything marked optional.

## Shared Book Clubs

Weekly and Monthly book clubs have separate suggestion lists. When using `/suggest-book` or `/books`, you can choose which club you're using. If you don't specify one, it defaults to Weekly.

### `/suggest-book`

Add a book to the club's suggestion list.

- `title` (required): The book's title.
- `author` (required): The author's name.
- `club` (optional): Choose Weekly or Monthly. Defaults to Weekly.

You can suggest as many books as you want! These suggestions are separate from your personal reading log.

### `/books`

View the books that have been suggested and see who suggested each one.

- `page` (optional): Choose which page to view. Defaults to page 1.
- `club` (optional): Choose Weekly or Monthly. Defaults to Weekly.

### `/add-genre`

Add a genre to the server's shared genre list.

- `genre` (required): The genre you want to add (for example, Fantasy).

### `/genres`

View the genres currently saved in the server's shared list.

- `page` (optional): Choose which page to view. Defaults to page 1.

## Bingo and Calendar

### `/add-prompt`

Add a prompt to our shared book bingo list.

- `prompt` (required): A short prompt to add (for example, Blue cover).

### `/bingo`

Generate a random 5-by-5 bingo card using 25 different prompts from the shared list.

### `/calendar`

Get a calendar image showing the current month's book club schedule.

The calendar marks:
- Thursdays: Weekly genre picks
- Saturdays: Weekly book picks
- 1st of the month: Monthly book picks
- Two days before the 1st: Monthly genre picks

## Book Exchange

### `/white-santa`

Sign up for our book exchange!

- `extra-book` (required): Choose True if you're able to buy an extra book if needed, or False if you aren't.

After running the command, Discord will open a private form asking for your book preferences and either a wishlist/registry link or your mailing address.

You can run the command again to update your information before assignments are made.

Your form is private in Discord, but the information is stored in the bot's database and can be accessed by Lauren.

## Your Private Reading Log

Your reading log is personal to you and is completely separate from the shared book suggestions.

Replies from these commands are private in Discord. Your entries are stored in the bot's database and can be accessed by Lauren.

### `/register-book`

Add a book to your personal reading log.

**Required options**

- `name`: The book's title.
- `author`: The author's name.
- `status`: Choose Want to read, Reading, Finished, or Did not finish.

**Optional reading information**

- `pages`: How many pages you've read so far.
- `total-pages`: The book's total page count.
- `percentage`: Your current progress as a whole number from 0 to 100. The bot will calculate the pages read for you and round to the nearest page. In order for this to work, the total-pages field must not be blank.
- `date-started`: The date you started reading, in `YYYY-MM-DD` format.
- `date-finished`: The date you finished reading, in `YYYY-MM-DD` format.
- `rating`: Your rating from 0 to 10. Decimals are allowed.
- `re-read-count`: How many times you've reread the book.
- `format-read`: Choose Physical, E-book, Audiobook, or Mixed.

**Optional book details**

- `genres`: The book's genres. Separate multiple genres with commas (for example, `Fantasy, Mystery`).
- `sub-genres`: More specific genres, also separated by commas.
- `cover-url`: A link to the book's cover image.
- `book-type`: Choose Fiction, Nonfiction, or Other.
- `publishing-year`: The year the book was published.
- `audience`: The intended audience (for example, Adult or Young Adult).
- `pacing`: Choose Slow, Medium, or Fast.
- `mood`: A word or two describing the book's mood (for example, Cozy or Dark).

### `/view-book`

Browse the books in your reading log.

Use the Previous and Next buttons to move between entries. Each book's number is shown in the footer.

- `book-title` (optional): Enter an exact book title to start there. If multiple books have the same title, it will start with the first match.

### `/find-book`

Search your reading log for a book and find its entry number. You'll need this number when using `/edit-book`.

- `title` (required): Enter all or part of the book's title. Capitalization doesn't matter.
- `page` (optional): Choose which results page to view. Defaults to page 1.

### `/edit-book`

Update information for a book already in your reading log.

First, find the book's number using `/find-book` or look for it in the footer when using `/view-book`.

- `book-number` (required): The number of the book you want to update.
- `new-title`, `new-author`, `status` (optional): Update the book's title, author, or reading status.
- `pages`, `total-pages` (optional): Update the number of pages read or the book's total page count.
- `percentage` (optional): Enter a whole number from 0 to 100 and the bot will calculate how many pages you have read.
- `genres`, `sub-genres`, `cover-url` (optional): Update the book's genres or cover image.
- `date-started`, `date-finished` (optional): Update the dates using `YYYY-MM-DD`.
- `rating`, `re-read-count` (optional): Update your rating or reread count.
- `book-type`, `format-read` (optional): Update the book type or reading format.
- `publishing-year`, `audience`, `pacing`, `mood` (optional): Update these book details.
- `clear-fields` (optional): Remove saved information by listing the option names, separated by commas. For example, `rating,date-finished`.

**A few things to keep in mind:**
- You can't clear the title, author, or status.
- You can't update and clear the same field in one command.

### `/view-stats`

View different statistics about your reading.

- `stat` (required): Choose which statistic you want to see from the dropdown.

You can check:
- Pages read and books finished by week, month, year, or all time.
- An overall reading summary.
- Genres and sub-genres.
- Book types and reading formats.
- Authors.
- Moods and pacing.
- Intended audiences.
- Reading statuses.
- Ratings and rereads.
- Average pages per finished book.

**A few things to know about the stats:**

- Weeks run Monday through Sunday.
- All time-based statistics use the America/New_York time zone.
- A book counts toward your finished-book statistics when its status is Finished and its `date-finished` falls within that time period.
- Page statistics count changes on the day you enter them, which may not be the actual day you read those pages.
- Your all-time page count includes the current page counts for books in every status, not just finished books.
