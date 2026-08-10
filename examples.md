# ICLR Plots — Examples

Intuition only. Names like “Method A” stand for any series.

## 1. Axis labels: name the quantity

**Bad**
```python
ax.set_xlabel("Evaluation setting used for the main comparison in Section 4")
ax.set_ylabel("How often the detector fires on positives at a fixed false-positive budget")
ax.set_title("Main results: our approach beats baselines")
```

**Good**
```python
ax.set_xlabel("Dataset")
ax.set_ylabel("TPR @ 1% FPR")
# no title — caption goes in LaTeX
```

**Why:** readers already have the caption; the axes should decode the ink, not restate the paper.

---

## 2. Square panel vs dashboard

**Bad:** `figsize=(12, 4)` for three grouped bars — looks like a slide, fonts vanish when shrunk to one column.

**Good:** `figsize=(3.3, 3.3)` + `ax.set_box_aspect(1)` — matches one-column width; ticks stay ~paper body size.

**Why:** conference PDFs are narrow; design for the printed box, not the monitor.

---

## 3. Legend inside, with headroom

**Bad:** legend outside to the right → breaks square composition and column fit.

**Bad:** legend over the tallest bar.

**Good:**
```python
ax.set_ylim(0.0, 1.12)  # small headroom only if needed
ax.legend(
    loc="upper center",
    bbox_to_anchor=(0.5, 0.98),
    ncol=4,
    fontsize=6.5,
    frameon=True,
)
```

**Why:** ink stays in one visual unit; slight y-extension is cheaper than an external legend.

---

## 4. Two conceptual groups → two palettes

Setup: five methods, first three are one family (e.g. prompting baselines), last two another (e.g. representation probes).

**Bad:** five arbitrary tab10 colors; groups invisible.

**Good:**
```python
colors = crimson_colors(3) + viridis_colors(2)
# order legend entries deliberately, short names:
labels = ["Judge", "Self-Eval", "Unrelated", "Ours", "Probe"]
```

**Why:** color encodes structure, not just identity. Viridis remains the default for the primary family.

---

## 5. Uncertainty is part of the plot

**Bad:** only mean bars across seeds/models.

**Good:** mean bars + std (or CI) error bars with thin caps.

**Why:** ICLR readers discount point estimates without spread; error bars are style *and* science.

---

## 6. Bold ticks + full frame + grid

**Bad:** default matplotlib — light ticks, missing top/right spines, no grid or neon seaborn grid.

**Good:**
```python
ax.grid(True, which="major")
ax.set_axisbelow(True)
for spine in ax.spines.values():
    spine.set_visible(True)
for lab in ax.get_xticklabels() + ax.get_yticklabels():
    lab.set_fontweight("bold")
```

**Why:** the frame defines a precise plotting region; bold ticks survive print; grid aids reading without dominating.

---

## 7. Power-of-ten ticks

**Bad:** horizontal `10^{-5}` labels colliding or unreadably tiny on a log axis.

**Good:** detect power-of-ten labels only; rotate −90° so they read bottom→top; leave `0.1` alone.

**Why:** scientific notation needs a different layout than plain decimals.

---

## 8. Skip clutter ticks

**Bad:** log axis from 0.01–1 with every minor-ish label including a leftmost tick that crowds the spine.

**Good:** keep ticks that support claims (e.g. operating points you discuss); omit decorative extremes the user flags as noise.

**Why:** every tick should earn its pixels.

---

## 9. Export pair

**Bad:** only `plt.show()` or a single low-dpi PNG.

**Good:** write `figure_name.pdf` and `figure_name.png` from the same `Figure`, tight bbox, small pad; close the figure.

**Why:** PDF for the paper, PNG for quick review — same geometry.

---

## 10. Visual QA (mandatory)

After save, open the PNG and check:

- Legend colliding with markers?
- Tick labels clipped by the tight bbox?
- Fonts too small at intended width?
- Spines missing? Title accidentally present?
- Colors distinguishable on white / in grayscale preview?

Fix before claiming the figure is done.

---

## Anti-patterns checklist

| Anti-pattern | Fix |
|---|---|
| Title duplicates caption | Remove title |
| Wide 16:9 single panel | Square / near-square |
| Legend outside by default | Inside + headroom |
| Long legend strings | Short names |
| Jet / rainbow | Viridis (+ optional crimson family) |
| Means only | Mean ± std |
| Explanatory axis text | Quantity name only |
| PNG only | PDF + PNG |
| Designed at 15 in then shrunk | Design at column width |
