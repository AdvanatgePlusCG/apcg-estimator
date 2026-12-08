# APCG Residential James Hardie Estimator

Rough-estimate web form for [Advantage Plus Construction Group](https://advantageplusconstructiongroup.com).
Residential projects only. Products: Hardie Lap (HardiePlank), Hardie Board & Batten
(HardiePanel vertical + HardieTrim battens), Hardie Shingle, and a Mix of the three
(equal 1/3 by default, adjustable with sliders).

Live page: https://advanatgepluscg.github.io/apcg-estimator/

## Embed on the website
```html
<iframe src="https://advanatgepluscg.github.io/apcg-estimator/"
        title="APCG rough estimator"
        style="width:100%;max-width:640px;height:720px;border:0;display:block;margin:0 auto;"
        loading="lazy"></iframe>
```

## Editing prices
Open `index.html` and edit the `PRICES` block near the top of the `<script>` section.
Each product has `low` and `high` totals at 500, 1,000, 2,500 and 5,000 SF.
`QUOTE_URL` sets where the "Request a free quote" button goes.

Rough estimate only. Final pricing is provided after an on-site inspection.
