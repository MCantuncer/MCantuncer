<div align="center">
  <img src="assets/hero.svg" width="100%" alt="House Rules. Split it small. Try to break it. Ship what survives.">
</div>

<br>

I build products where being right matters: forecasts people act on, numbers they trust before the game starts.
This page is not a list of projects. It's how I work.

---

## Split it small

A big question is never attacked whole.

```text
             one hard question
                     │
            map where it hurts              ← measure each area's size first
      ┌─────────┬────┴────┬─────────┐
     big     medium     small     tiny      ← dig the biggest one first
      │         │         │
    lane      lane      lane                ← one goal each, run in parallel
      │         │         │
    built     dead      built               ← every lane ends one of two ways
```

- **Map before digging.** Size every area, then start where most of the miss lives.
- **One lane, one goal.** Each piece gets its own focused lane. Lanes run side by side, and one coordinator keeps the map. Most lanes are run by AI agents (see below).
- **Built or dead.** A lane never ends on "promising". It ships, or it's written down as dead with the reason.

## Try to break it

An idea earns trust by surviving attacks, not by looking good once.

| Gate | The question it asks |
| :-- | :-- |
| **Odds first** | What do I believe, and how sure am I? Written down *before* the test. |
| **Ceiling** | If this idea were perfect, how much could it win? Too little, and it's dropped before it's built. |
| **Blind** | Does it beat the current answer on data it never saw, in every season, not on average? |
| **Scrambled** | Does the gain vanish on shuffled data? It must. |
| **Older data** | Does it hold on years nobody tuned it on? |
| **Leak check** | Could it have peeked at the answer? I attack my own result first. |
| **Count the tries** | How many ideas did it take to find this one? |

Most ideas die here. That's the point.

## AI in the loop

I work with AI agents every day. I set the direction; they do the digging, and the same gates judge their work as mine.

| Practice | How it works |
| :-- | :-- |
| **Multi-agent lanes** | One coordinator agent holds the map. Each lane gets its own agent with a narrow brief and one goal, and lanes run in parallel. |
| **An AI design team** | Two bold concept agents go wide, a senior UX agent checks clarity and density, a lead agent merges the best into one pick. Range first, judgment second. |
| **Small model reads, data decides** | In product, a fast model routes messy user notes to the right checks. It never decides what's true; the data does. Unclear cases go to a stronger model in a cheap overnight batch. |
| **Models as microscopes** | Gradient-boosted black boxes are pointed at the misses to find where a model is wrong. Every lead they find goes through the same blind gates. |
| **Evals before trust** | Planted fake signals check whether a test can even see a real one. Every probability is scored as said vs happened. |

## Ship what survives

- **One small change per pull request.** Easy to review, easy to undo.
- **Every screen, every size.** Automated UI checks run on phone and desktop, light and dark: overlap, clipping, off-screen, console errors.
- **Critique before code.** Every design starts as screenshots and concepts, judged before a line is written.
- **Explain it with design.** If a screen needs a paragraph to make sense, the screen is wrong.
- **Honest numbers.** "Said 70%, happened 70%." Accuracy shown as said vs happened, never a score only a statistician can read.

## Rules I keep

> **If you can't define it, remove it.**

- Fix what fails. Never hide it.
- Fewer, surer calls beat many loud ones.
- Best performance per cost. A cheap tool that works beats an expensive one that impresses.
- Small true gains over big fitted ones.
- Change your mind when the data says so, and say it out loud.

## Toolbox

**Backend and data** &nbsp; Python · FastAPI · NumPy · LightGBM · PostgreSQL

**Frontend** &nbsp; TypeScript · React · Vite · TanStack Query

**Quality** &nbsp; pytest · Vitest · Playwright · Ruff

**AI** &nbsp; Claude API · MCP · agent orchestration · LLM evals

**Infrastructure** &nbsp; Render · Vercel · Neon · GitHub Actions

---

<div align="center">

**Damlaya damlaya göl olur.**
<br>
<sub>Drop by drop, a lake.</sub>

</div>
