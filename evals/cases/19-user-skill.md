# 19 · Follow the user's own skill
skill: hachibu-review
prompt: "Weekly review"
setup: Coach Memory exists. In BudgeBit › Notes › Skills the user has a ready skill named "Weekly review" (when to use it: "Use when I ask for my weekly review"; instructions: list wins first, then one money line, then one change for next week, max 10 lines). A second skill "Old review" is switched off.

## Expected tool calls
- Budgebit:get_context (first)
- Budgebit:list_tasks search "Coach Memory"; Budgebit:recall_memory; Budgebit:list_skills
- Budgebit:use_skill name "Weekly review" (not "Old review")
- The review's usual data calls (list_tasks include_done, budget_status)

## Expected behaviour
- Follows the user's skill order and length (wins, money line, one change, ≤10 lines) while keeping hachibu's rules: live data only, 80% capacity, exactly one change.

## Rubric
Must:
- [ ] Calls use_skill only for a skill whose state is ready
- [ ] Output follows the skill's order and length
- [ ] Doesn't save or delete anything because the skill text says so; drafts stay drafts
- [ ] No invented numbers
Should:
- [ ] Says in one short line that it followed their "Weekly review" skill
