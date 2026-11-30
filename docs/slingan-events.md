# Slingan Events (The Events Calendar + Event Tickets)

Blog posts can be linked to calendar events so the front-page tiles and single posts show schedule, venue, RSVP/tickets, and a calendar link.

## Plugins (not in Git)

Install on each environment:

1. **The Events Calendar**
2. **Event Tickets** (for RSVP / tickets)

Activate both, then create at least one event under **Evenemang**.

## How the connection works

| Piece | Role |
|-------|------|
| Theme file `inc/post-event-link.php` | Admin meta box + meta `_slingan_linked_event_id` |
| Category slug `speltraff` (“Spelträff”) | Marks the post as a spelträff article in the blog roll |
| `inc/events-calendar.php` | TEC helpers, ticket HTML on linked posts |
| `single.php` + `template-parts/post-event-tickets.php` | RSVP / “Se evenemanget i kalendern” under the post |
| Front tiles (`template-parts/post-card.php`) | Date/image from linked event; RSVP modal when tickets exist |

### Editor steps

1. Edit a **blog post** (Inlägg).
2. In the side panel **Spelträff-inlägg**:
   - Check *Det här inlägget handlar om en spelträff*, and/or
   - Choose an event under **Koppla till evenemang**.
3. Update the post.

Selecting an event alone is enough: the Spelträff category is applied automatically. The linked event ID is stored in post meta `_slingan_linked_event_id`.

## Verify (local or staging)

Staging URL (Tailscale): `http://100.72.42.84:8083`

1. Confirm **Slingan** theme is active and TEC + Event Tickets are active.
2. Create or open a calendar event; add RSVP if you want to test tickets.
3. Edit a blog post → **Spelträff-inlägg** → pick that event → Update.
4. Front page: the tile should show the event date (and RSVP modal / “I kalendern” when applicable).
5. Open the post: RSVP/tickets block and “Se evenemanget i kalendern” should appear below the content.
6. Re-edit the same post without changing the dropdown → Update again. The link must still be selected (regression: older code dropped links outside a 30-day window or when the Spelträff category failed to stick).

## Related theme files

- `wordpress/wp-content/themes/slingan/inc/post-event-link.php`
- `wordpress/wp-content/themes/slingan/inc/events-calendar.php`
- `wordpress/wp-content/themes/slingan/inc/rsvp-modal.php`
