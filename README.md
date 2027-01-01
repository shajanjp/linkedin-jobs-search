# LinkedIn Jobs & Posts Search

### Multiple roles. Multiple locations. One search.

LinkedIn limits how many job roles and locations you can select. This tool lets you add as many as you like and combine them into one search. Select the roles and locations you want, then click **Find jobs on LinkedIn** to open your search in a new tab.

## Usage

Open `index.html` in your browser - no installation or build step required.

- Add job roles and locations, then select the ones you want to include in your search.
- Optionally include on-site, hybrid, or remote as search keywords.
- Click **Find jobs on LinkedIn** to open LinkedIn Jobs with your selected roles and locations in a new tab, or copy the combined search link.
- Roles and locations are saved in browser storage and can be exported or imported as JSON.
- Switch to the **Posts** tab to search LinkedIn posts mentioning job openings. Add keyword rows, choose **AND** or **OR** for each row, and add as many keyword items as you like to each row by typing a keyword and pressing comma (Enter and comma-separated pasted text also work). Items in a row join with spaces for **AND** (implicit AND) or with `OR` for **OR** rows, and rows combine with spaces, so an AND row with `nodejs` and `sql` plus an OR row with `Berlin` and `Japan` gives `"nodejs" "sql" ("Berlin" OR "Japan")`. Avoiding explicit AND operators keeps the query within LinkedIn's operator limits and leaves room for OR groups. The generated query is editable. Choose posts from the past 24 hours, past week, or past month, sorted by date posted.

To add a location, copy its `geoId` from a LinkedIn Jobs search URL. Work arrangements are included as keywords. Post search settings, the edited query, and the active tab are saved with your existing preferences.

Built with plain HTML, CSS, and JavaScript.

Not affiliated with LinkedIn. Built by [Shajan](https://shajanjacob.com/).
