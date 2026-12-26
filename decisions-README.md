# Decision records

One page per topic, one record per question that was settled: the question, what was chosen, the other options, and why. A friend who tests the app can read it and say whether they agree, without reading code.

Each record is short but exact: every number, price, date and name stays, and the prose around them goes. It is at most 1,000 characters, from its heading to its last line. It has:

- **Heading:** the question in plain words, on one line, numbered from 1 on its page, in the order the records were added.
- **Decision:** one sentence: what was chosen, who chose, the date, and where it comes from ("from a note line" or "from the autopilot question").
- **Alternatives:** one bullet per option, the chosen one first and marked "(chosen)". When the options were not recorded: "Not recorded, to fill in with Roel." When none were weighed: "No other options were weighed: Roel's wish."
- **Why:** one or two sentences.
- **Undo:** what changing it later costs, in a few words.

A friend who reviews can add a line `Review: {name} agrees / disagrees / comment` under a record.

Only decisions the project owner made are recorded. The small choices Claude makes alone stay in the feature's note.

Files are named `yyyyMMdd-{topic}.md`, after the day of the topic's first decision. A later decision on the same topic goes into the same page. When a record replaces an earlier one, the old record gets a line `**Replaced by** {link} ({date}): {what changed}.` and the new one `**Replaces** {link}.`

## Pages

| Page | Topic |
|---|---|
| [20261208-build-and-release.md](decisions-20261208-build-and-release) | Language, how the app gets on the phone, app ID, test phone, release key backup, when the build pipeline runs, how a tablet is tested, who may see and reuse the code, which checks run by themselves, how the release is signed, what watches the dependencies, whether the APK is shrunk |
| [20261208-event-list.md](decisions-20261208-event-list) | Which calendars show, declined events, events of several days, today and ended events |
| [20261208-look.md](decisions-20261208-look) | The styles, the background, soft edges, which styles get built, the widget list preview, keyboard focus, Metro's tiles and accent, how a press shows, where the background ends, the app screen's colours, the ninth style, what happens to a long title beside the time, whether Ticket and Board move the time to the right, where a longer explanation goes, how today stands out, which events stand out, whether the style Clean stays |
| [20261208-taps-and-refresh.md](decisions-20261208-taps-and-refresh) | What a tap does, the time left of an event that is on, what the refresh button does, a tap without Google Calendar, text and display size, how fast the widget follows a change, whether the widget has a refresh button |
| [20261208-widget-size.md](decisions-20261208-widget-size) | How wide the widget is, the smallest and default sizes, what a narrow or a wide widget shows, how long a text can be |
| [20261222-settings.md](decisions-20261222-settings) | Where the settings are, calendar labels and the filter, settings per widget, the extra switches, what Done does with a typed label, where the calendars are read, whether the Edit screen says what a change did, which labels Show lists, whether a shared calendar shows twice, whether the space and text sizes can be set, where those sliders start, how you see more settings at once, whether the time can stand on the right of the card, what it shows there, where the location goes with it, whether the today widget gets the setting, what stands there while an event is on, which settings get an (i), whether the space above a day can be set, where that slider starts, whether a day heading may be lower than 44 dp |
| [20261223-setup.md](decisions-20261223-setup) | How Android taking calendar access away is stopped, how the app screen shows the setup, how someone learns to pick calendars, where the app says how to change a widget, which add button stands out |
| [20261223-credits.md](decisions-20261223-credits) | Whether RSVP credits the widget it is based on, where the credit shows, how much the app says, how the reason is worded, which of his apps it links to, how much of the credit stays in sight, whether the app links to its maker's own pages, what the buttons in the credits look like, what the app says about its maker |
| [20261223-wiki-from-docs.md](decisions-20261223-wiki-from-docs) | Whether the wiki holds pages written by hand |
| [20261223-app-logo.md](decisions-20261223-app-logo) | Which logo the app gets, the README picture |
| [20261223-privacy.md](decisions-20261223-privacy) | Whether the app says that RSVP sends nothing from your phone, how the sentence is worded |
| [20261226-readme-style.md](decisions-20261226-readme-style) | The style the README is written in |
