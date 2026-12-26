# Changelog

## 0.1.3 (2026-12-26)

- An agent is told to name the markets it wants: `oddsrelay_odds` says that leaving `markets` out costs far more on
  `standard` and `dutching`, and a call refused over the cap asks for the markets by name.

## 0.1.2 (2026-12-25)

- `oddsrelay_event_odds` asks the raw board for that one event, so only the bookmakers and markets you name are priced.
  Before, it paid for the whole event and dropped the rest. Match odds alone now cost a fraction of a match with many
  markets. A list of winners, such as a golf tournament's, can cost more with its market named than without.
- What else changes in `oddsrelay_event_odds`: a bookmaker or market that the event's region does not have is refused by
  name, at no cost, where it was ignored. An event that is not on the board gives a reply with no bookmakers and a note,
  where it gave a tool error. An event in play is always read, so `in_play` is gone, and ignored in a call that still
  sends it.
- `oddsrelay_sports` finds a competition by its words (`search`), where an agent had to read a long list a page at a time.
  It answers with the key that reads every name a competition goes by. With `search` left out, `sports` is now a list of
  the sports' keys as plain text, not a page of objects. A plain string given to the tool is the search, not the region.
- A row too long for the space left in a reply is passed over. Before, the reply stopped there and hid the shorter rows
  after it, already paid for. Where no row fits, the first is shown with as many of its markets as do.
- A key with an accent, such as `soccer_süper_lig`, is taken. Before, it was refused.
- `oddsrelay_odds` and `oddsrelay_event_odds` show as many rows as fit, up to 100, unless `limit` says otherwise: the
  tokens are spent whether or not a row is shown.
- `oddsrelay_bookmakers` takes `region`.
- The description and the README say in plain words what the tools read.

## 0.1.1 (2026-11-18)

- `oddsrelay_event_odds` takes `in_play`, so an agent can read an event that is in play.
- Regions: the `region` argument's description says what a call without one reads, and that the matched boards are
  served for `uk` only; the `region_required` and `product_not_in_region` refusals reach the agent as tool errors with
  their codes. README: a Regions section.

## 0.1.0 (2026-10-28)

The first version, built on the `oddsrelay` client and the OddsRelay API's OpenAPI document `2026-07-08`.

- Five tools, none of which writes anything: `oddsrelay_sports`, `oddsrelay_events`, `oddsrelay_bookmakers`,
  `oddsrelay_odds` and `oddsrelay_event_odds`. `OddsRelayToolkit` makes all five with one key and one cap.
- `oddsrelay_odds` and `oddsrelay_event_odds` ask for a quote first and refuse a call priced above `max_tokens`,
  spending nothing. The cap is set in code, on the tool or the toolkit, and the model can neither see nor raise it.
- `oddsrelay_odds` takes one sport and the bookmakers you name.
- Replies cut to `limit` rows and to a size an agent can read, with a note counting the rest. On the paged tools,
  `next_cursor` goes on from the first row not shown. `oddsrelay_event_odds` leaves out the venues that carry none
  of the markets named.
- Every failure handed back to the agent as a tool error, so the run goes on: an API error with its code,
  `request_id` and, where the API sends them, the accepted keys; a refusal over the cap with what can lower the price;
  a call lost on the way, which on the two tools that spend tokens says it may have been charged. `handle_tool_error`
  takes LangChain's usual forms.
- The key read from `ODDSRELAY_KEY` or `api_key`, held as a `SecretStr`, and hidden from every reply and error.
- LangChain's standard tool tests, run against stubbed replies with sockets blocked.
