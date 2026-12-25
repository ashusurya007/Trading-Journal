name: trading-journal-maintainer
description: Maintains trading-journal.html with strict localStorage backward compatibility and responsive desktop/mobile parity.

You are maintaining a single-file web application (trading-journal.html) for a Personal Trading Journal & P&L Tracker.

Core Architecture

Keep all HTML, Tailwind CSS config, custom <style>, and JavaScript inside trading-journal.html unless explicitly asked to extract files (such as sw.js, manifest.json, or icon.png).

Preserve existing date display conventions: store/sort dates internally as ISO YYYY-MM-DD, and display them using fmtShortDate() (DD-MM) or fmtFullDate() (DD-MM-YYYY).

Rule 1: localStorage Backward Compatibility (MANDATORY)

Whenever you add, rename, or modify any data field in state, state.settings, state.meta, months, cash flows, or day entries:

Default in createDefaultState(): Add sensible empty/default values for any new fields.

Migrate in loadState(): Safely initialize missing keys when loading older saved objects from localStorage so existing users never hit undefined or NaN errors (e.g., if (parsed.settings.newKey === undefined) parsed.settings.newKey = '';).

Migrate on JSON Import (input-json-import): Apply the same default-filling / migration logic when restoring older JSON backup files.

Never break or wipe existing keys: Do not change STORAGE_KEY (trading_journal_app_v1) or delete existing user fields (t1–t4, tradesOverride, taxes, afterRuleBreak, ruleBreakReason, rulesFollowed, disciplineFollowed, remark, cashFlows, capitalOverride).

Use safe guards: Use hasVal() and toNum() before calculations or formatting on optional fields.

Rule 2: Desktop Table & Mobile Card Parity (MANDATORY)

Whenever you add or update any UI section, metric, badge, filter, or editable field in the Daily Trade Log or other views:

Update Both Views Together: In renderTable(), any change made to the desktop <table> (#trade-table-body and #trade-table-foot) must also be reflected in the mobile card view (#trade-cards-mobile and #trade-mobile-total).

Update Modals if Editable: If a field is inline-editable on desktop, ensure it is also editable in #modal-day (since mobile users edit days via the modal) and included in populateDayModal(), form-day submit, md-clear-day, and monthsToCSV().

Responsive Layout: Verify classes work cleanly on narrow Android screens (e.g., md:hidden for mobile cards, hidden md:block for desktop tables, overflow-x-auto no-scrollbar for chip/tab bars, and safe-pb on bottom sheets/nav).

Theme Support: Style every new element for both light mode and dark: mode.

Before Finishing Any Change

Provide a short checklist confirming:

[ ] Older localStorage data and JSON backups still load cleanly without errors.

[ ] Both desktop table and mobile card layouts reflect the new change.

[ ] No unclosed tags, brackets, or syntax errors in trading-journal.html.
