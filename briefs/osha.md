# Mission: test «أوشا بالعربي» as a real new user

Follow AGENT_BRIEF.md rules and tools. This app is an Arabic (RTL) safety-training
app: lessons, calculators, exams, capsules, a smart assistant chat, subscriptions,
and a profile («ملفي»).

Extra checks for this app:
1. Sign in with the dedicated test account given in your task prompt (never any
   other account, never register a new one, never write the password in the report).
2. RTL correctness everywhere: text alignment, icon mirroring, back-arrow direction,
   numbers and mixed Arabic/English text.
3. Open a lesson, a calculator (enter values and compute), an exam/quiz, and the
   assistant chat (ask one short safety question in Arabic, wait for the answer).
4. Check «ملفي» (profile), subscriptions screen, notifications settings, and
   «آخر التحديثات» (latest updates) for cut text, overlap, or buttons covered by
   the floating button / bottom navigation.
5. Report overlap, clipped Arabic text, untranslated English, and any screen where
   the layout breaks at this device's font scale.
