# CCD Verse of the Day

A WordPress plugin that imports a year of daily Bible readings from a reading-plan spreadsheet and shows today's readings at the bottom of every page, with a link to the passages on BibleGateway.

It works with any theme and needs no theme code.

## Install

Copy this folder to `wp-content/plugins/ccd-verse-of-the-day/` (or upload it as a zip) and activate **CCD Verse of the Day**.

Requires WordPress 6.0+, PHP 7.4+ and the PHP `zip` extension.

## Import a reading plan

Go to **Bible Readings > Import** and upload the year's workbook. Either of two layouts works, and each sheet is read in whichever layout fits it:

- **One sheet per month** (like `CCD Bible Reading Plan 2026.xlsx`). Each sheet is named after its month (`January`, `February`, …), with a header in row 1, the day of the month in column B, and the Psalm, Old Testament and New Testament readings in columns C, D and E.
- **The year on one sheet** (like `DBR for Website 2027.xlsx`). The sheet can have any name. Each day is a row that starts with its date (`1 Jan`, `1st January`, `Jan 1` or a real Excel date), and the text cells after the date are the readings. Weekday names and plain numbers on the row, such as a *Day* or day-number column, are ignored, and so are title and header rows above the first date.

The year comes from the file name, or you can enter it on the form. Each day becomes one reading titled with its cells joined by semicolons, e.g. `Psalm 1; Genesis 1; Matthew 1`.

If a sheet has a weekday column, the preview checks it against the year. When none of the weekdays match, for example because the file name says 2026 but the plan is for 2027, the preview says which year they do fit, so you can cancel and enter that year instead.

Importing happens in two steps. **Preview import** reads the file and lists every day as *Add*, *Update* (with the old readings shown struck through) or *Unchanged*, along with any rows it had to skip. Nothing is saved until you click **Import**. A preview expires after an hour.

Importing the same year again updates existing days rather than duplicating them, so you can fix a mistake in the spreadsheet and re-import it. You can also edit or add individual readings under **Bible Readings**.

Readings are only visible in the admin, in the footer bar and through the [today endpoint](#rest-endpoint). They have no public URLs, and they aren't exposed through the standard REST API, search or feeds, so future days stay hidden.

## Display

### Footer bar

By default, today's readings appear in a full-width bar on every page:

> 📖 Today's Bible Passages: **[Psalm 1; Genesis 1; Matthew 1](https://www.biblegateway.com/passage/?search=Psalm%201%3B%20Genesis%201%3B%20Matthew%201&version=NIVUK)**

With the Kadence theme the bar sits directly above the site footer. With other themes it appears at the end of the page. Turn it off with **Show on every page** under **Bible Readings > Settings**. The settings page also sets the label text and the BibleGateway translation (NIVUK by default).

### Shortcode

`[ccd_verse_of_the_day]` prints the same readings as inline text, with no bar or icon. It takes the font and colours of wherever you put it, so it works in a paragraph, a sidebar widget or a footer column, and you can use it with the bar on or off.

- `[ccd_verse_of_the_day]` shows: Today's Bible Passages: **Psalm 1; Genesis 1; Matthew 1**
- `[ccd_verse_of_the_day label="Read today:"]` uses a different label.
- `[ccd_verse_of_the_day label=""]` shows just the link.
- `[ccd_verse_of_the_day extra="0"]` leaves out the [text after the readings](#text-after-the-readings).

### Text after the readings

Under **Bible Readings > Settings > Text after the readings** you can add the same text after the readings every day, such as a link to a daily devotional:

> 📖 Today's Bible Readings: **[Psalm 124:1-8; Micah 1; 1 John 2:28-3:10](#)** | [See Daily Devotional](#)

- **Text**: put the words to link in square brackets, e.g. `| [See Daily Devotional]`. Everything else, such as the `|` separator, is shown as typed, so you can change it. Only the first pair of brackets is a link. Without brackets, the whole text is the link.
- **URL**: where the link goes. It opens in a new tab. Leave it blank to show the text without a link (the brackets are removed).

Leave the text blank to show nothing. The text appears in the footer bar and the shortcode, and the REST endpoint returns it as `extra_text` and `extra_url`.

The [Daily Bible Readings card](#daily-bible-readings-card) never shows the text after its readings. Instead, when a URL is set, the card's link goes to it, showing just the bracketed words (see [Reading plan link](#reading-plan-link)).

### Daily Bible Readings card

For a featured spot such as the home page, insert the **Daily Bible Readings card** block pattern. In the block editor, open the inserter (+), go to **Patterns > Christ Church Dunstable** (or search "bible") and choose the card. It shows a "DAILY BIBLE READINGS" eyebrow, today's readings and a link to the reading plan, styled to match the home page's "Join us" card. The styling comes from the plugin, so the card looks the same on any page or theme.

In the editor, the card shows the shortcodes as text. The readings and link appear on the published page.

### Reading plan link

Set the card's link under **Bible Readings > Settings > Reading plan link**: a URL, such as a page or a PDF from the Media Library, and the link text. Update the URL there each year and every card follows. Leave it blank to hide the link. You can also use the link anywhere with the shortcode:

- `[ccd_reading_plan_link]` uses the link text from the settings.
- `[ccd_reading_plan_link text="Download the 2026 plan"]` uses different text.
- `[ccd_reading_plan_link plan="1"]` always shows the reading plan link (see below).

When the [text after the readings](#text-after-the-readings) has a URL, `[ccd_reading_plan_link]` links there instead, using the bracketed words (e.g. "See Daily Devotional") and opening in a new tab. Cards already on pages switch over too. Clear that URL to bring the reading plan link back.

The page shows the latest reading dated today or earlier, using the site's timezone. Readings don't depend on WP-Cron or scheduled posts, so the bar updates at midnight even on a quiet site. The result is cached until midnight and cleared whenever a reading changes.

### Styling

The bar takes its colours from the Kadence theme's global palette: palette 1 (maroon) for the background and palette 9 (white) for the text. It uses the theme's body font and content width. If you change the palette in the Customizer, the bar follows. With other themes it falls back to the Christ Church Dunstable colours. To set the colours directly, override these custom properties:

```css
.ccd-votd-bar { --ccd-votd-bar-background: #832427; --ccd-votd-bar-text: #fff; }
```

The shortcode text only adds bold to the link and otherwise inherits the theme's styles.

### REST endpoint

External services can fetch today's readings from:

```
GET https://example.org/wp-json/ccd-votd/v1/today
```

```json
{
  "date": "2026-01-01",
  "references": "Psalm 1; Genesis 1; Matthew 1",
  "url": "https://www.biblegateway.com/passage/?search=Psalm%201%3B%20Genesis%201%3B%20Matthew%201&version=NIVUK",
  "version": "NIVUK",
  "extra_text": "| See Daily Devotional",
  "extra_url": "https://example.org/devotional/",
  "reading1": "Psalm 1",
  "reading2": "Genesis 1",
  "reading3": "Matthew 1"
}
```

`extra_text` and `extra_url` are the [text after the readings](#text-after-the-readings), with the brackets removed. Both are empty strings when it isn't set.

`reading1`, `reading2`, … are the passages from `references`, split on the semicolons, in order. There is one property per passage, so a day with two passages has only `reading1` and `reading2`.

It needs no authentication and returns the same reading as the footer bar, from the same cache. `date` is the reading's own date, which is earlier than today if a day has no reading. When there is no reading at all it returns `404` with the code `ccd_votd_no_reading`. Only today's reading is available; future days stay hidden.

### Filters

- `ccd_votd_show_footer_bar` (bool): show or hide the footer bar on a given page.
- `ccd_votd_html` (string, array `$reading`): change the inline markup, which the shortcode and the bar both use.
- `ccd_votd_rest_today` (array, array `$reading`): change the REST endpoint's response data.

## Licence

GPL-2.0-or-later.
