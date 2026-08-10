---
name: iclr-plots
description: >-
  Produce ICLR/NeurIPS-grade matplotlib figures: bold ticks, square axes, visible
  grids, concise labels, viridis (or distinct family palettes), in-axes legends,
  PDF+PNG export. Use when creating, restyling, or reviewing publication plots,
  paper figures, matplotlib/seaborn charts, camera-ready figures, or when the
  user mentions ICLR-grade, conference-quality, or publication plotting.
---

# ICLR-Grade Publication Plots

Apply these rules whenever making or revising figures meant for ML conference papers.
They are **style rules**.

For before/after patterns, see [examples.md](examples.md).

## Non-negotiable style contract

Quote these as the baseline quality bar:

1. **Bold x-ticks and y-ticks**
2. **Neat, visible major gridlines** (behind data)
3. **No title** on single-panel paper figures (panel letters belong in LaTeX, not `ax.set_title`)
4. **Clean, square plots** with **boundaries (spines) on all four sides**
5. **Font sizes that match the paper body** when the figure is pasted in (~8–10 pt at final print width)
6. **Clean, readable legends** — default **upper right**, **inside** the axes
7. **Concise axis labels** that name the quantity, not explain the method
8. **No caption** in the figure file (captions live in LaTeX `\caption{}`)
9. **Viridis** as the default sequential / categorical colormap for primary series

Later refinements that are part of the same bar:

10. Prefer **compact square** figures (`figsize` near square + `ax.set_box_aspect(1)`), not wide dashboard canvases
11. **Mean ± std** (or CI) error bars when aggregating across seeds/models — show uncertainty, not only means
12. Keep the **legend inside** the plot; if it collides with data, add a little **y-axis headroom** rather than placing the legend outside
13. For crowded legends: **horizontal**, slightly smaller font, near the top inside the axes
14. **Rotate power-of-ten tick labels 90°** so they read **bottom → top** (first glyph nearest the axis)
15. Drop **clutter ticks** that do not aid reading (e.g. a log-axis tick that only crowds the left edge)
16. Export **PDF + PNG** (vector for paper, raster for slides/Slack)
17. Use a **second palette family** only when encoding a second conceptual group (e.g. primary methods = viridis; contrasting baselines = light crimson/reds). Do not invent a rainbow of unrelated hues.

## Workflow

When asked to plot or restyle figures:

```
Plot QA:
- [ ] rcParams / shared style applied once
- [ ] Square aspect; spines on all sides; inward ticks
- [ ] Bold tick labels; major grid on, axisbelow
- [ ] No in-figure title/caption (unless user explicitly wants panel labels for multi-panel debug)
- [ ] Axis labels short and quantity-named
- [ ] Legend inside axes (upper right default; horizontal top if many entries)
- [ ] Viridis (or approved second family for a second group)
- [ ] Uncertainty shown when aggregating
- [ ] Power-of-ten ticks rotated if present
- [ ] Saved as PDF + PNG at paper-ready size
- [ ] Opened PNG and visually checked (overlap, clipping, tiny fonts)
```

1. **Choose final print width first** — typically one-column (~3.25–3.5 in) or two-column (~6.5–7 in). Build the figure at that physical size; do not design huge and shrink later.
2. **Apply shared style** once (see [reference.md](reference.md)); do not restyle each axis ad hoc.
3. **Draw data** with thin black edges on bars/markers when helpful; keep line widths ~1.2–1.6 pt.
4. **Finish axes**: square box, spines, bold ticks, grid, concise labels, in-axes legend.
5. **Save** PDF+PNG with tight bounding box and small pad.
6. **Visually inspect** the PNG at 100% zoom. Fix collisions before declaring done.

## Typography & size

| Element | Target |
|---|---|
| Base / axes labels | ~9 pt serif |
| Tick labels | ~8 pt, **bold** |
| Legend | ~7–8 pt (drop to ~5.5–7 if many series) |
| Title | **omit** for paper panels |
| Font family | serif (`DejaVu Serif` is a safe default) |

**Rule of thumb:** after placing the figure in a two-column PDF at intended width, tick labels must still be readable without zoom. If not, increase pt size or widen the panel — do not rely on “it looked fine at 12 in on screen.”

## Axes geometry

- Default to **square data panels**: `figsize=(w, w)`-ish and/or `ax.set_box_aspect(1)`.
- Prefer **reduced width** compact panels over landscape dashboards for bar/metric comparisons.
- Show **all four spines**.
- Ticks **inward** on all sides (`xtick.top`, `ytick.right` True) unless a twin axis owns the right side.
- `ax.set_axisbelow(True)` so grid sits under bars/lines.
- Grid: major only, `linewidth≈0.5`, `alpha≈0.4–0.5` — visible, not noisy.
- Chance / null baselines (e.g. 0.5 for AUROC-like metrics): light dashed gray line, not a legend entry unless necessary.

## Labels, titles, captions

| Do | Don't |
|---|---|
| `ylabel="AUROC"` | `ylabel="Area under the ROC curve of our method vs baselines"` |
| `xlabel="Dataset"` | `xlabel="Which evaluation dataset was used in §4.2"` |
| Leave title empty; caption in TeX | `ax.set_title("Figure 2: Results...")` |
| Short legend names (`"Probe"`, `"Judge"`) | Long paper titles as legend entries |

Multi-panel figures in the paper: label panels with `\textbf{(a)}` in LaTeX, or tiny corner text only if the user asks. Prefer no `fig.suptitle` in camera-ready exports.

## Color

**Default:** sample **viridis** for *N* series (avoid the extreme yellow/purple endpoints; e.g. linspace ~0.08–0.82).

**Second family:** only when the reader must instantly see two *groups* (e.g. black-box vs white-box, Ours vs Prior). Use a short **light crimson / reds** ramp for the secondary group so it stays distinct on white printouts. Within a group, neighboring hues must still be separable in grayscale if possible.

**Avoid:** jet/rainbow, neon-on-white, too many categorical colors, encoding more than one unordered category with viridis alone when groups matter.

Bars: `edgecolor="black"`, `linewidth≈0.6`. Markers: thin black edge (`mew≈0.4`) often helps print.

## Legends

Priority order:

1. `loc="upper right"` inside axes
2. If crowded: `loc="upper center"`, `ncol=k`, slightly smaller fontsize, `bbox_to_anchor` near top **inside**
3. If still overlapping data: raise `ylim` a little (e.g. to `1.05` or `1.15`) so the legend sits in empty headroom — still inside
4. Last resort only: outside legend (hurts square composition and column fit)

Always `frameon=True` with light edge for readability on grid.

## Aggregation & error bars

When reporting across models/seeds/runs:

- Plot **mean** with **std** (or bootstrap CI) error bars
- `capsize≈2–3`, thin `elinewidth`
- Missing series → NaN / skip; do not invent zeros
- Order methods/categories deliberately (user order beats alphabetical)

## Log / scientific axes

- Prefer readable tick formatters (`%g` or `LogFormatterSciNotation` as appropriate)
- **Omit** ticks that only clutter (user-specified skips win)
- For **power-of-ten** labels (`10^{-5}`, `10^3`, …): rotate **-90°**, `ha="left"`, `va="center"`, `rotation_mode="anchor"` so text reads bottom→top
- Do **not** rotate plain decimals (`0.1`, `1`)
- If the user asks for **equal visual spacing** of log-like operating points (for comparing sparse FPR budgets, etc.), that is an explicit readability choice — implement with a discrete categorical or blended scale only when requested; default remains true log scale

## Export

```python
fig.savefig(out.with_name(out.name + ".pdf"), bbox_inches="tight", pad_inches=0.02)
fig.savefig(out.with_name(out.name + ".png"), bbox_inches="tight", pad_inches=0.02, dpi=200)
```

- Use a path helper that does **not** break on dotted stems (model names with `.`); prefer `f"{stem}.pdf"` over naive `Path.with_suffix` when stems contain dots
- `dpi≈200` for PNG preview; PDF is the archival artifact
- `plt.close(fig)` after save in batch scripts

## What not to do

- Seaborn/matplotlib default themes as the final look
- Giant titles repeating the caption
- Legends outside by default, or overlapping critical markers
- Non-square “slideshow” aspect for single metric panels
- Rainbow colormaps; unmarked twin axes; hidden spines on two sides only
- Font sizes that look fine fullscreen but vanish at column width
- Explanatory paragraphs as axis labels
- Only PNG for the paper (always keep PDF)

## Agent behavior

- Prefer a **shared style module** (one `rcParams` block + small helpers) over copy-pasted styling in every plot function
- Match existing project helpers if present; otherwise introduce minimal shared style consistent with this skill
- When restyling, preserve scientific content (data, metrics, splits); change presentation only
- After generating figures, **read the PNG** (image read) and fix issues you can see: clipped labels, legend collisions, uneven panels, weak contrast
- Keep code lean — style constants once, plot functions thin
