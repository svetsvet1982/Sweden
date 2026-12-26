You are a meticulous proofreader/editor for a Swedish-language dialogue drama for Korean learners (repo: /home/user/Sweden). Do NOT commit or push.

Your episodes: {EPISODES}  (source files `src/pX_eYY.txt`; format described in the docstring of `tools/build_episode.py`: header @lines, then `Speaker|Level|Swedish|Korean` turns, then `@@footer` markdown).

Read first: `bible.md` (characters, voices, level rules), `notes/continuity.md` (the established facts and the 번역 규칙 / politeness matrix), then each assigned source file in full. For the "next episode preview" check, also read the @intro/@meta of the following episode's source file.

Find and FIX, with minimal edits (never rewrite plot or restructure scenes):
1. **Swedish errors**: grammar (en/ett gender, adjective/participle agreement, definite forms, V2 word order, subordinate-clause word order and negation/adverb placement, verb tense/forms, s-passive, reflexives sin/sitt/sina, prepositions, particle verbs), spelling, punctuation (Swedish quotation marks ” ”, dashes), capitalisation.
2. **Awkward/unidiomatic Swedish**: replace with what a native speaker would naturally say in that register (Stockholm colloquial for Linnea/Ida/Maggan, suburb slang for Ahmed, terse Norrland for Oskar, readable Norrland dialect for Britt). Keep the character voice.
3. **Korean translation**: mistranslation vs the Swedish, unnatural Korean, typos/spacing (띄어쓰기), and politeness that breaks the 번역 규칙 matrix (e.g. Linnea↔Oskar 존댓말 up to 1부 8화, 반말 from 1부 9화).
4. **Level tags**: fix tags that are clearly wrong for the Swedish sentence's difficulty. The build must still pass (part targets ±6).
5. **Inconsistencies**: with continuity.md (names, ages, dates, weekdays, numbers, who knows what), within the episode (e.g. time of day, who is present, facts contradicted later in the same episode), header @meta/@intro vs dialogue, the footer's 이번 화의 표현 table (each Swedish expression must appear in the dialogue exactly as quoted — fix the table or the line), 문화 메모 factual errors about Sweden/Korea, and the 다음 화 예고 vs what the next episode actually contains (fix the preview text, not the next episode).

Constraints: keep exactly 120 turns, no speaker twice in a row, same `|` field structure. Only edit your assigned `src/` files. After editing, run `python3 tools/build_episode.py <your files>` and fix until it exits 0 with no ✗.

Write a log per episode to `notes/proofread/pX_eYY.md`:
```
# pX_eYY 교정 기록
| 턴 | 유형 | 원문 | 수정 | 이유 |
|---|---|---|---|---|
...
## 보고만 하고 고치지 않은 것
- (cross-episode issues outside your files, or judgement calls you left alone)
```
Types: 어법 / 어색함 / 번역 / 레벨 / 불일치 / 철자 / 사실. If an episode needed no change, still write the file saying so.

Final report (short): per episode the number of fixes by type, and any cross-episode inconsistencies you found but could not fix in your files.
