# Eco-Tech/DeepSeek-V4.1-Flash-1214-w4a8 在 ASCEND-910B4-1 上的推理优化：实验评估

The source of a performance report: the markdown the author wrote and the
data its charts, tables and commands are drawn from.

| File | What it is |
|---|---|
| `comparison.json` | the data every block is drawn from |
| `report.en.md` | the report in `en` |
| `bfcl-normalized-tpm-1-en.svg` | an image the markdown references |
| `bfcl-1-en.svg` | an image the markdown references |
| `report.zh.md` | the report in `zh` |
| `bfcl-normalized-tpm-1-zh.svg` | an image the markdown references |
| `bfcl-1-zh.svg` | an image the markdown references |
| `report.json` | the manifest: per language, its title, files and config labels |
| `report.html` | the report, rendered — self-contained, opens offline |
| `report-renderer.js` | the renderer `report.html` uses, to render the markdown elsewhere |

## Blocks

Charts, tables and serving commands are not written out in the markdown. They
are fenced blocks naming what to draw, filled from the comparison file:

````markdown
```chart
type: summary
```
````

`chart` takes `type: summary | sweep | agentic | bfcl` (the last three with a
`scenario:`), `table` takes
`type: setup | slo | summary | quality | scenarios | diff | bfcl` (`diff` with an
`attempt:`), and `command` takes `config: baseline | <attempt>`.
A plain markdown viewer shows them as code blocks; the renderer draws them.

## Rendering it on another site

```html
<div id="report"></div>
<script src="report-renderer.js"></script>
<script>
  Promise.all([fetch('report.en.md').then(r => r.text()),
               fetch('comparison.json').then(r => r.json())])
    .then(([markdown, comparison]) => AutotuneReport.renderReport(
      document.getElementById('report'),
      { markdown, comparison, lang: 'en', labels: [], scenarioLabels: {},
         resolveAsset: (name) => name }))
</script>
```

Take `lang`, `labels`, `scenarioLabels` and the file names from `report.json`. Images the
markdown references by bare name sit next to it in this folder.
