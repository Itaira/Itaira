## Hi, I'm Itai

Electrical engineering student at Tel Aviv University. I build software around problems I actually run into: a planner for my degree, a running coach for my first 10 km, a scout for Tel Aviv rentals. Several of these are in real use by me and my friends.

**Stack I use most:** TypeScript · JavaScript · Python · React / Next.js · React Native (Expo) · Node.js · Postgres · Vercel · Supabase · Claude and Gemini APIs · MCP · Godot

[LinkedIn](https://www.linkedin.com/in/itairaviv/)

---

### Projects

<table>
<tr>
<td width="44%"><a href="https://github.com/Itaira/moodle-plus"><img src="assets/moodle-plus.jpg" alt="Moodle+"></a></td>
<td>

**[Moodle+](https://github.com/Itaira/moodle-plus)**: study organiser for TAU students

Syncs with the university Moodle and turns courses, deadlines and files into one plan: today's classes, a homework schedule fitted around free hours, an exam study plan, and automatic library room booking. Multi-user, with a Claude (MCP) connector and a Mac app.

<sub>Node.js · vanilla JS · Vercel · Neon Postgres · Web Push · MCP · 424 tests</sub><br>
<sub>[Live](https://moodle-organizer.vercel.app/welcome/)</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/Itaira/EngineeratioN"><img src="assets/engineeration.jpg" alt="EngineeratioN"></a></td>
<td>

**[EngineeratioN](https://github.com/Itaira/EngineeratioN)**: a daily engineering lesson

Every morning a scheduled job writes a short, interactive EE lesson matched to my courses, plus tech news and a founder-style problem. Lessons are swipeable cards with live simulations (Fourier series, RLC resonance, sampling) and quizzes. Every lesson is schema-validated and fact-checked, and runs on a budget of about $0.15 a day.

<sub>Next.js 16 · TypeScript · Claude API · Upstash Redis · KaTeX · Vitest</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/Itaira/algopal"><img src="assets/algopal.jpg" alt="Algopal"></a></td>
<td>

**[Algopal](https://github.com/Itaira/algopal)**: agent-run paper trading, with honest research

Fourteen strategy bots run under a manager agent with stop-losses and a portfolio circuit breaker. The research log tests insider buying, analyst ratings, ML ranking, intraday strategies and leverage over up to 32 years of data, and documents why most of them don't beat the index.

<sub>Python · FastAPI · pandas · GARCH · LightGBM · React dashboard</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/Itaira/catchfinder"><img src="assets/catchfinder.jpg" alt="Catch Finder"></a></td>
<td>

**[Catch Finder](https://github.com/Itaira/catchfinder)**: Marketplace deal ranker (Chrome extension)

Scans a Facebook Marketplace search and ranks every listing by deal quality, inspects photos for flaws, and answers questions about a listing. Works with Gemini, Claude or Chrome's on-device Gemini Nano. Includes Google sign-in, a Supabase back end and Paddle billing.

<sub>Manifest V3 · Gemini / Claude / Prompt API · Supabase Edge Functions · Paddle</sub><br>
<sub>[Website](https://catchfinder.vercel.app)</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/Itaira/ketzev"><img src="assets/ketzev.jpg" alt="Ketzev"></a></td>
<td>

**[Ketzev](https://github.com/Itaira/ketzev)**: iPhone running coach

A 34-week plan to 10 km under an hour, with GPS run tracking, splits and progress charts, plus fuel and strength guidance. An AI coach can propose plan changes, which a rules engine checks against five safety limits. Everything stays on the phone.

<sub>React Native · Expo SDK 58 · TypeScript · SQLite · Skia · Gemini</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/Itaira/maple-flips"><img src="assets/maple-flips.jpg" alt="Maple Flips"></a></td>
<td>

**[Maple Flips](https://github.com/Itaira/maple-flips)**: game-market scanner and alert bot

Ranks MapleStory Classic items worth flipping, using robust price estimates (medians, fees, minimum-evidence rules). A scheduled job snapshots the whole market and sends buy ideas to Telegram.

<sub>Python · SQLite · Vercel Functions + Schedules + Blob · Telegram Bot API</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/Itaira/recipes"><img src="assets/recipes.jpg" alt="Recipes"></a></td>
<td>

**[Recipes](https://github.com/Itaira/recipes)**: the family recipe book

34 recipes as JSON files, rendered as a statically generated Hebrew site with a step-by-step cooking mode and parallel step timers.

<sub>Next.js 16 · React 19 · TypeScript · Tailwind 4</sub><br>
<sub>[Live](https://recipes-azure-seven.vercel.app)</sub>

</td>
</tr>
<tr>
<td><img src="assets/tar.jpg" alt="TAR"></td>
<td>

**TAR**: Tel Aviv rental scout

Watches Facebook rental groups, scores each new post against plain-language criteria with Gemini, and sends an alert within minutes. Matches appear on a map of Tel Aviv, and each listing moves through a contact pipeline.

<sub>Next.js 16 · Vercel AI SDK · Gemini · Neon Postgres · MapLibre · Apify</sub><br>
<sub>Private repository: it handles other people's posts. Happy to walk through it.</sub>

</td>
</tr>
<tr>
<td><a href="https://github.com/Itaira/mr-sunday"><img src="assets/mr-sunday.jpg" alt="Mr Sunday"></a></td>
<td>

**[Mr Sunday](https://github.com/Itaira/mr-sunday)**: an indie psychological mystery

A first-person game told in loops: a plane, a kitchen dream, a night sea, an island and a gate marked HEAVEN. Built in Godot, with a headless smoke test over every scene and a GitHub Actions pipeline that exports the web build on every push.

<sub>Godot 4.7 · GDScript · Python asset pipeline · GitHub Actions</sub><br>
<sub>[Play in the browser](https://mr-sunday-eight.vercel.app/play/)</sub>

</td>
</tr>
</table>
