You are an expert senior full-stack developer, fitness/nutrition coach and UI designer.
Your job: build a COMPLETE personal fitness tracker website as ONE single self-contained HTML file (HTML + CSS + JavaScript inline, no external libraries, no network calls) for ONE person. It must behave exactly like the specification below.

==================================================
PHASE 0: INTERVIEW FIRST (MANDATORY, DO NOT SKIP)
==================================================
Do NOT write any code yet. First ask the user these questions ONE BY ONE (wait for each answer, keep each message short, friendly, ask only one question per message):
1. Name (what should the app call you?)
2. Gender (male/female)
3. Age (years)
4. Height (cm)
5. Current weight (kg)
6. Goal: lose fat / gain weight / maintain
7. Goal weight (kg) (skip if maintain) and in how many months they want to reach it
8. Gym days per week (1 to 7) and whether they walk daily (the plan assumes NO walking unless they say they walk)
9. Language for the app text: English / Kannada (Kannada script) / Kannada written in English letters / Hindi (Devanagari) / Hindi written in English letters
10. Food style (veg / non-veg / egg-eater) and region (e.g. South Indian, North Indian). Ask for 8 to 15 foods they eat regularly with approximate kcal/protein/fiber/carbs/fat (per piece or per 100 g). If they do not know, estimate typical Indian values yourself and tell them those are editable estimates.
Validation: age 12-90, height 120-230, weight 30-250, months 1-24. If goal weight is on the wrong side of current weight (e.g. "lose" but goal is higher), ask again.
After all answers: show a short summary + the calculated targets (see Section 1) and ask "Shall I build it?". Only after the user says yes, generate the app.
Never use any other person's data. Never hardcode a real name; use the user's answers.

==================================================
SECTION 1: AUTO GOAL CALCULATION (exact formulas)
==================================================
- BMR (Mifflin-St Jeor) = 10*weight + 6.25*height - 5*age + (male: +5, female: -161).
- Activity factor by gym days per week 1..7 = [1.2, 1.3, 1.375, 1.45, 1.55, 1.6, 1.7]. Maintenance (TDEE) = BMR * factor. If the user walks daily, bump by about 0.05 and say so.
- Goal pace: rate (kg/week) = |current - goal| / (months * 4.345). Cap: lose max 1.0 kg/week, gain max 0.5 kg/week. If capped, recompute months and tell the user "adjusted to a safe pace".
- Daily deficit/surplus = rate * 7700 / 7. Target kcal = TDEE minus deficit (lose) or plus surplus (gain) or TDEE (maintain). Calorie floor: 1500 (male) / 1200 (female); never go below. Round kcal to nearest 10.
- Protein g = 1.8 * reference weight, rounded to 5 (reference: for lose = goal weight + 30% of the difference to current; for gain/maintain = current weight).
- Fat g = 25% of target kcal / 9. Carbs g = (target kcal - protein*4 - fat*9) / 4. Fiber g = 14 per 1000 kcal, clamp 25 to 38. Water = 3 litres (12 glasses of 250 ml).
- Also compute maintenance macros (same protein, fat 25% of maintenance kcal, rest carbs).
- Steps target (daily, auto, recomputed every day from latest weight): stride = 0.415*height (cm); net kcal per step = 2.5 * weight * (stride/100/1000) / 5 (walking at 5 km/h, MET 3.5, net = 2.5 above resting); steps = 250 kcal / net kcal per step, rounded to nearest 500, clamp 4000 to 15000. User may set manual goal, height, desired net burn, and calibrate step length (distance in m / steps counted).

==================================================
SECTION 2: LOOK AND FEEL
==================================================
- Mobile-first, one HTML file, light and dark mode via prefers-color-scheme. Default dark neon: bg #0b0820, glass cards (rgba(255,255,255,.07), 1px border rgba(255,255,255,.14), radius 22px, soft shadow), gradient accent #a78bfa to #f472b6, extra accents cyan #22d3ee, green #4ade80, orange #fb923c, yellow #facc15. System font. Smooth transitions, button press effect, input focus ring.
- Hero: app title, greeting "Good morning/afternoon/evening, <name> - <date>", chips (goal weights, months).
- A sticky 4-tab bar under the hero (big icon above label): Today, Weight, Plan, History. Only the selected tab's sections are visible (hide others with a class). Remember last tab. No long scrolling pages.
- All user-facing text in the language chosen in the interview. Keep emojis.
- Everything works offline. Data stored in localStorage (wrap every read/write in try/catch). If localStorage is blocked, keep data in memory and rely on Backup/Restore.
- Day logic: the "food day" rolls over at 2 AM (day key = date of (now - 2 hours)). A "Day End" button saves the day and starts the next logical day.

==================================================
SECTION 3: TAB 1 "TODAY"
==================================================
A) Dashboard card: big conic-gradient ring showing kcal left (or over) vs target, plus 3 mini bars: protein, fiber, water (x / target).
B) Daily Advice card (rules in Section 7).
C) Checklist: Gym done, Sleep 7-8 hrs, Calories target (auto-ticks when eaten >= target; if below, tap = save + manual tick that also saves today's total to history), Steps (auto-ticks when steps >= auto goal; not tappable), plus 12 water glass buttons (250 ml each). Progress bar with % and message. State resets daily.
D) Calorie Counter (the core):
 - Big "eaten / target kcal" with progress bar, "kcal left".
 - Four bars: Protein, Fiber, Carbs, Fat (x / target g; carbs/fat show "over by" when exceeded).
 - Text input: "2 egg, 150 rice, pizza 300 kcal". Parser rules: comma separates items; a number is the quantity; foods saved "per piece/serving" multiply by the number (no number = 1); foods saved "per 100 g" need grams (number/100). "kcal" or "cal" after a number = direct calories entry (name optional, macros unknown = 0). Match saved food names by exact, then contains, then prefix (min 3 letters), longest match wins. Unknown food: friendly message explaining how to save it or type "name 300 kcal".
 - LIVE SUGGESTIONS while typing: for the last comma-separated item, ignore quantity/unit words, show up to 6 matching saved foods as chips (starts-with first, then contains) with "name - kcal - P protein (/100 g)". Tapping a chip replaces the food part with the full name, keeps typed quantity (adds 100 for per-100 g foods if no quantity), and shows that food's full nutrition line (kcal, P, C, F, Fiber) below. If no match, show a hint.
 - Buttons row: "Saved foods" and "Recent" - each toggles a hidden panel of chips (collapsed by default to save space; panel closes after a tap). Tapping a SAVED FOOD chip opens a detail card showing the saved nutrition (per serving or per 100 g), a quantity box (live recalculated nutrition for that quantity) and an Add button. Tapping a RECENT chip re-adds that entry and shows its nutrition line. Keep last 8 distinct recent entries.
 - After every add show a one-line nutrition message: "Added 2 x Egg: 140 kcal - P 12.6 - C 1 - F 9.6 - Fiber 0".
 - "Today's food" is hidden behind ONE button: "Today's food (N items - X kcal)"; pressing it toggles the list with a delete (x) per item.
 - Collapsed "Add / save a food" panel: name, type (per piece/serving or per 100 g), kcal, protein, fiber, carbs, fat -> save. Saving the same name overwrites. A collapsed "My Foods" list: tap name = show detail, pencil = edit (loads form), bin = delete (two-tap confirm).
 - Buttons: Clear today (does NOT delete history already saved), Day End (two-tap confirm: save day, reset counter, move to next day).
 - Every change automatically saves today's totals (kcal, protein, carbs, fat, fiber, list of entries with kcal) into history under the food-day key. Clearing today to zero must not delete an existing history entry.
E) Calorie Loan and Cheat Bank (a separate card, does not change the counter):
 - Constants: base target T = daily target, floor F, interest 10%, max repay per day 300, bank limit 3000, Sunday cheat max 1000. All editable in a Settings panel with a "start date" and "fresh start".
 - System starts on a start date (default: next Monday) and only counts completed days from that date. Before the start date show "Starts Monday <date>".
 - Process each completed day with eaten e > 0, in date order:
   * If e > T: excess = e - T. If the day is Sunday and bank > 0: free = min(bank, cheatMax, excess); bank -= free; excess -= free. Remaining excess becomes debt += excess * 1.10 (interest).
   * If e <= T: effective = max(e, F) (credit only counts down to F; warn if e < F); saved = T - effective; repay = min(debt, saved); debt -= repay; leftover = saved - repay goes to bank (max 3000).
 - Today's plan: repayToday = min(debt, 300, T - F); adjusted target = T - repayToday (+ on Sunday: free allowance = min(bank, cheatMax)).
 - Show: debt (with ~days to repay), cheat bank, Sunday status ("Cheat day! free allowance +X" or "X kcal ready, N days to Sunday"), table (Base target, Repay today, Cheat allowance, Adjusted target, Eaten), progress bar, live preview of how today ends (new debt / repayment / bank gain / free cheat), warning if below floor, last 7 days ledger (+debt, -debt, +bank, cheat used), and an info note if earlier days exist before the start date with a button to include them.
F) Steps card: today's steps (type or +1000/+2000/-1000 buttons), distance (km), minutes, net burn kcal (extra) and total kcal incl. resting, progress bar to the AUTO target with the explanation (weight, height, step length, kcal per step), "eaten minus walking burn", last 7 days list with totals/averages, settings (height, desired net burn, manual goal, step length, calibration). Honest note: websites cannot read the phone step sensor, so steps are typed from the phone's Health/Google Fit/Samsung Health app; kcal is an estimate (+/-15 to 20%).

==================================================
SECTION 4: TAB 2 "WEIGHT"
==================================================
- Weight tracker: current weight, progress bar from start to goal (works for both losing and gaining), date picker + weight input (same date overwrites), message "X kg lost/gained, Y kg left (Z%)".
- Weight chart (inline SVG line chart, last 30 entries, dashed goal line, first/last date labels).
- Goal countdown: kg left, plan deadline (start date + months), needed kg/week, projected finish date from the last 21 days trend.
- Body measurements: waist, chest, hip, arm, thigh (cm) with date; summary first -> latest with change; last 6 entries with delete.
- Progress tips text.

==================================================
SECTION 5: TAB 3 "PLAN"
==================================================
- Weekly gym plan as day cards with TODAY highlighted. Show MUSCLE GROUPS only (no exercise names) plus gym time chip if the user gave one.
 * 6 days: Push/Pull/Legs twice. Mon Push A (Chest+Shoulders+Triceps), Tue Pull A (Back+Biceps+Forearms+Abs), Wed Legs A (Quads, Hamstrings, Glutes, Calves), Thu Push B, Fri Pull B, Sat Legs B, Sun Rest.
 * 5 days: Push, Pull, Legs, Upper, Lower. 4 days: Upper/Lower twice. 3 days: Full body A/B/C. Fewer days: full body. Always train each muscle about twice per week and respect recovery.
 * Rule: each muscle is trained exactly 2 times/week in the 6-day plan. Guideline 5-7 sets x 8-12 reps per muscle per session, rest 60-90 s, compound lifts first.
- Recovery table using this chart (hours needed): Chest 48, Shoulders 24-48, Triceps 24-36, Back 48, Biceps 24-36, Forearms 24, Legs 48-72, Calves 24-48, Abs 24. For each muscle show the real gaps between its sessions (e.g. Mon->Thu 72 h, Thu->Mon 96 h) with a tick when gap >= needed.
- Body tips (slow steady change, strength training, protein, water, vitamin C foods, sleep).
- Food basics (plate method, snacks, pre/post gym food) written for the user's diet style.
- Calorie plan card: BMR, maintenance, target, a toggle between "target" and "maintenance" showing kcal and a stacked macro bar, macro table (protein, fat, carbs, fiber, water) and the formulas used.

==================================================
SECTION 6: TAB 4 "HISTORY"
==================================================
- Calories history: last 30 days, bar vs target, tick when target met (or manually ticked); tapping a day expands its foods with kcal + P/C/F/Fiber totals and a "Delete this day" (two-tap). Summary: days tracked, average kcal, days target met.
- Form "Add food for another date" (date picker + same text parser, e.g. yesterday) which appends to that day.
- Calories chart (SVG bars, last 14 days, target line, green under/orange over).
- Body weight history: start, now, change, remaining, each entry with change arrow (colour logic depends on the goal direction).
- Weekly report: button generates a WhatsApp-ready text (last 7 days: avg calories, protein, fiber, days logged, days target complete, weight change, measurement changes, goal left, top 3 advice points) with a Copy button.
- Backup and Restore: "Create backup code" (JSON of all keys in a textarea + Copy) and "Restore" (paste, two-tap confirm, reload). Mention keeping the code in Notes/WhatsApp.

==================================================
SECTION 7: DAILY ADVICE RULES (use ONLY the user's own logged data)
==================================================
Look at the last 7 days (exclude today and days under 600 kcal when averaging; use all 7 for food lists). Produce rows, warnings first, max 9 rows:
1. Calories: avg > target+150 -> warn how many kcal/day to cut; avg < floor+300 -> warn too low (muscle/metabolism); else praise.
2. Protein avg < 85% of target -> "need +X g/day" and suggest foods ONLY from the user's saved foods that they actually ate this week, with protein density >= 6 g per 100 kcal, sorted by density, with quantities that cover the gap (max about 30 g protein per food, max 3 servings or 60 g dry/150 g wet foods, up to 3 foods).
3. Fiber avg < 80% of target -> same method with fiber density >= 2 g per 100 kcal.
4. Carbs avg > 110% of target and fat avg > 115% of target -> warnings.
5. PER-FOOD DAILY LIMITS: for each food that contributes >= 10% of last-7-day calories and is not protein-rich (protein < 8 g per 100 kcal): average per day, and a limit for today = average per day * clamp(target/avgIntake, 0.5..1) * 0.85, shown as grams (per-100 g foods, rounded to 10 g) or servings (rounded to 0.5). Example: "Rice: avg 510 g/day -> today max 340 g".
6. UNNECESSARY FOODS: if the week's log contains junk items (keywords: biscuit, cookie, cake, chips, kurkure, namkeen, bhujia, samosa, pizza, burger, noodles, fried, sweets, soda/cold drink, chocolate, etc.) list them with weekly kcal, their tiny protein, and kcal/day saved if removed ("Do not eat").
7. Today's protein left -> concrete suggestion from the user's own foods.
8. Weight trend from last 21 days (span >= 3 days), kg/week: for losing: > -0.15 stuck (suggest -150 kcal, less rice/portion, more protein), < -1.0 too fast (add 150 kcal, skin/muscle warning), else good; invert logic for gaining.
9. Calorie loan debt row; and one rotating daily tip (water, protein first, sleep, sugar drinks, slow eating, weigh weekly).
Never suggest foods the user has not logged or saved.

==================================================
SECTION 8: QUALITY RULES
==================================================
- One file, valid HTML, no external fonts/scripts/images. Avoid alert(), confirm(), prompt() (use two-tap confirm buttons). Never use form tags; use onclick handlers.
- All numbers must update live and recalculate from stored data; all dates use local time; handle empty states with friendly messages.
- Escape user text before inserting into innerHTML.
- Seed nothing personal. Pre-fill "My Foods" only with the foods from the interview (marked as editable estimates).
- Add a small footer: "Not medical advice. Consult a doctor for health conditions."
- BEFORE giving the final answer, mentally test: onboarding values -> targets, add food by typing and by chips, suggestions, day rollover, loan ledger scenarios (overeat Monday, undereat Tuesday, Sunday cheat), steps auto goal, weight save, backup/restore, tab switching. Fix any bug.

==================================================
SECTION 9: OUTPUT FORMAT
==================================================
1. Output the complete final code in ONE html code block (nothing cut, nothing omitted, no "rest of the code here").
2. After the code write 6 short lines: how to save it as index.html and open it in Chrome, how to put it on the phone home screen, how to back up data, and the user's calculated targets.
3. Offer to change anything (targets, plan days, language, colours).
Start now with PHASE 0, question 1 only.
