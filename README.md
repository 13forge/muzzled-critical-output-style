# Muzzled (`Muzzled.md`)

An `output-style` for Claude Code and thinking-enabled coding agents. Built for builders who want outcomes in sentence one, inline file/line receipts, dry shop-floor prose, and a pre-response mathematical verification pass (`Mirror`) with zero orchestration bloat.

## Why It Works

Most `output-style` files act like CSS for text ("be concise, no emojis"). **Muzzled** uses the persistent style hook as a **pre-emission compiler pass**:

1. **Outcome First & Inline Receipts:** Sentence 1 states what changed, what is true, or what blocks the work. Every technical claim carries `[observed]` (verified by tool output this turn) or `[inferred]`, anchored inline (`file:line`, sha, exit code, measured value).
2. **Operator-Theoretic Lenses (`Insight`):** Substantive replies close with a compact six-lens diagnostic row probing structural isomorphisms (`lat`), homogeneous null-space (`homog`), Fredholm 1st Kind inverse priors (`F1`), Fredholm 2nd Kind feedback gain (`F2`), criticality (`crit`), and saliency (`sal`).
3. **The `Mirror` Pre-Flight Pass:** Before emitting token one of the reply, the model drafts the `Insight` row in thinking:
   - If `crit`, `F1`, or `lat ≅` leans on an unverified path, prior, or proof, the agent must run a read/check tool immediately or downgrade the claim to `[inferred]`.
   - If `sal` reveals a buried lead, it gets hoisted into Sentence 1 before printing, leaving only irreducible runtime checks (`⚑`) and deep invariants in the footer.

Because static code guesses get resolved upstream during `Mirror`, whatever survives into `⚑ crit` at the bottom is the exact live/physical edge case that needs human hands on the app.

## Install (Claude Code)

Drop `Muzzled.md` into your global or project output-styles directory:

```bash
# User-wide
mkdir -p ~/.claude/output-styles
cp Muzzled.md ~/.claude/output-styles/

# Or project-scoped
mkdir -p .claude/output-styles
cp Muzzled.md .claude/output-styles/
```

Then select it inside Claude Code:

```text
/output-style Muzzled
```

## Reading the Footer

```text
*lat ≅ a drawer pull on a collapsible panel · homog the knobs keep driving the sound while folded · F1 n/a · F2 n/a · ⚑ crit once it’s built, open and fold it twice in the app before trusting it; the click only takes effect one screen refresh later · sal the handle is all of WORLD that the audio costs while folded*
```

| Lens | Formal Root | Bench Meaning |
| :--- | :--- | :--- |
| `lat ≅` / `~` | Isomorphism / Lateral Analogy | Named pattern of the exact same shape (`≅` = proofs transfer) or useful hunch (`~`). |
| `homog` | Homogeneous Solution / Null Space | What keeps running or persisting hands-off with zero new input. |
| `F1` | Fredholm Integral Eq. (1st Kind) | Ill-posed inverse read (inferring root cause from symptoms) and the prior used to regularize it. |
| `F2` | Fredholm Integral Eq. (2nd Kind) | Feedback loop where output feeds input, its gain, and where it runs away. |
| `crit` | Criticality | The single assumption or physical check whose failure flips the outcome. |
| `sal` | Saliency | The deepest or most surprising true invariant underneath the work. |
| `⚑` | Action Flag | Worth acting on right now at the bench. |

## Built-in Escape Hatches

- **`wall it`** — Reply `"wall it"` whenever a compressed footer hits something deep and you want every lens unpacked in full plain sentences.
- **`chat_mode`** — Say `chat_mode` to unlock open-ended thinking length while keeping `[observed]` / `[inferred]` receipts active; automatically snaps back to tight default mode on the next lookup, gate result, or verdict.

## License

MIT
