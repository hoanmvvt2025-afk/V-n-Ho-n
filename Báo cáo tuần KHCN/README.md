# Báo cáo tuần KHCN

The visual system of the Phòng KHCN weekly-report page: the internal tool where each person picks their name, updates their rows (chỉ tiêu, chính sách, nhiệm vụ, kế hoạch tuần tới) and the head of department exports the week to Excel for Ban giám đốc.

## Content fundamentals

- Vietnamese throughout, plain office register. Name things the way the department's template names them: "Đầu mối", "Ngày cập nhật", "Kỳ này (lũy kế tháng)", "Cùng kỳ tháng trước", "Giai đoạn".
- Statuses are written in capitals exactly as the template's Trạng thái column: `CHƯA CẬP NHẬT`, `GIỐNG TUẦN TRƯỚC`, `THIẾU NGUYÊN NHÂN`, `HẠN ĐÃ QUA`. The passing state is sentence case: "Đã cập nhật".
- Buttons say what happens: "Cập nhật", "Không đổi", "Lưu và ghi ngày 30/11", "Bắt đầu tuần mới". Destructive actions confirm in place ("Bấm lần nữa để xóa hẳn"), never in a browser dialog.
- Dates are dd/mm (dd/mm/yyyy where the year matters). Figures use the template's thousands comma: 74,967; ±% always signed with one decimal: +10.3%, -8.4%.

## Visual foundations

- **Ground and cards.** `bg` behind, `panel` cards with a 1px `line` border and `radius-lg`. No shadows. A row that fails a check gets a reddened border, not a fill.
- **One accent.** `accent` (deep telecom green) marks the action and where you are: the primary button, the active nav item, group headings. It never carries meaning about data.
- **Semantic pills** carry the data state: `ok`/`ok-bg` passed, `bad`/`bad-bg` must fix, `warn`/`warn-bg` needs a decision (move to GĐ 3, delete the row), `off`/`off-bg` not reported. Red and green always come with a word, never colour alone.
- **The yellow cell.** `period` is used only for what the đầu mối tổng hợp sets each week (the week chip, the kỳ báo cáo inputs), echoing the template's ô vàng.
- **Numbers** sit in `mono` with tabular figures so kỳ này / cùng kỳ / tuần trước line up.
- **Type.** Be Vietnam Pro for everything (full Vietnamese diacritics), IBM Plex Mono for figures. Scale: page-title 24, section 16, row-title 14/600, body 14, meta 12.5, label 11.5 uppercase with letter-spacing.
- **Layout.** Left rail of 8 screens on desktop; on phones the rail becomes a sticky scrolling tab strip and cards stack. Side gutter ≥ `space-4`.

## Iconography

None. The page uses words, pills and numbers; no icon set, no emoji.
