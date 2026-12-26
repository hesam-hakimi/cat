Not ready yet. Done: blocks 3, 4 and 5. Still to do are the eight items below. Items 4 to 8 are my decisions of 16 December on your contract points; each of them needs a test that fails without it.

1. The pilot test. I ran it on 26 December at 8e082d6, against the SQL Server of the development sandbox. That is its target, and I run it again when you are done. It failed: current and change differ from the ninth digit after the point, because the pilot converts each amount to four digits after the point before it sums and your statement does not. Previous and percentage are equal.
   - My decision of 26 December: the test compares current, previous and change rounded to four digits after the point, and the percentage exactly. The statement gets no rounding and no cast for this.
   - Once the test is switched on, it does not skip. When the Registry is out of reach or lacks something that the test needs, it fails and says what is missing. That database lacked the migration script of ASKTD-83 until 26 December; it is applied now.

2. The guarded boundary. The test calls the raw dispatch and the SQL tool directly, so its plan statement goes around the policy and the access check. Send it through the boundary. After that, the boundary is the only caller of the raw dispatch.

3. Record 0015. Decisions 11 to 16 carry the date 16 December 2026. Decision 12 names the seven methods of item 4. Decision 14 is right once item 2 is done. Add items 4 to 8 as my decisions of 16 December 2026, with the same label. I read the final text before I approve.

4. Point 1, the shape. The method names the shape and accepts only the seven names of the Story; there is no separate field. Another value is refused on save with a clear message, and a stored plan with another value is refused before any SQL is built.

5. Point 4, the filters. Each allowed filter names its field, its operator, the parameter that feeds it, and whether it is required. Nothing is tied by a name, and there is no fallback to the only parameter. A filter without a parameter, or without a known operator, is refused on save. A required filter without a value stops with a clear message; an optional one adds no condition.

6. Point 5, several measures. Latest versus previous snapshot and top-N return every measure that the plan declares. A top-N plan names the measure that ranks; without it the save is refused. The order of the list ranks nothing.

7. Point 6, N. It comes only from the plan, which lists the allowed values and names the default; a top-N plan without them is refused on save. An N outside the allowed values is refused with a clear message. The code holds no default and no maximum.

8. Point 7, a share whose total is zero. That row has no value, NULL; the other rows keep theirs.

Your point 2 needs nothing here: the live path of the Chat is not part of this pull request. Your point 3 is item 1.

Tell me here when all eight are pushed, with the commit.
