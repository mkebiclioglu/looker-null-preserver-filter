# Null Preserver Filter for Looker Studio

Use this multi-select filter when a report needs to keep rows with a missing category. Viewers choose named categories in a dropdown. The filter silently includes the rows you marked as missing.

## Example

Suppose a report stores conversions by channel and total visits in a separate row. You want each channel’s share of **all visits**.

| Channel | Conversions | Visits |
| --- | ---: | ---: |
| Email | 12 | 0 |
| Search | 8 | 0 |
| NULL | 0 | 200 |

Selecting Email alone would remove the row with 200 visits. This filter keeps it, so `SUM(Conversions) / SUM(Visits)` returns **6%**. Selecting both channels returns **10%**. Use a regular filter if the denominator should also change with the selected channel.

## Prepare the dimension

Convert missing values to the literal text `__NULL__` before the chart receives them. Choose a field where that string cannot be a real category. An empty string is a separate value.

For a SQL source, include a field like this in your query.

```sql
SELECT
  COALESCE(channel, '__NULL__') AS channel_filter,
  conversions,
  visits
FROM traffic
```

In Looker Studio, the equivalent calculated field for a text dimension is `IFNULL(channel, "__NULL__")`.

## Add the visualization

The [manifest](manifest.json) references assets in `gs://better-looker-filter-v10`. Use that path if the manifest is available there, or [host a copy](#host-a-copy) in your own bucket.

1. Edit the report and open **Community visualizations and components**. Choose **Explore more**, then **Build your own visualization**.
2. Enter the Cloud Storage directory containing `manifest.json` as the manifest path. Submit and select **Null Preserver Filter**.
3. Bind `channel_filter` to **Dimension to Filter**. The [configuration](viz-config.json) accepts one dimension. Enable filter interactions and use the same data source for the test chart.
4. Select **Email** and check that the chart still shows 200 visits. The dropdown should show Email and Search only.

[Google’s loading guide](https://developers.google.com/data-studio/visualization/load-viz) covers the report editor.

## Check the filter behavior

The [JavaScript bundle](nullPreserver-bundled.js) hides the marker in `getUniqueValues()` and adds it to every selection in `emitFilter()`. For the sample data, expect these results.

| Visible selections | Values sent to the chart |
| --- | --- |
| Email | `Email`, `__NULL__` |
| Email and Search | `Email`, `Search`, `__NULL__` |
| None | `__NULL__` only |

If missing rows disappear, inspect the calculated field in a table before applying the filter. Look for the exact marker, verify the dimension binding and check for other report filters that exclude it. If the marker appears as a choice, check its spelling and whitespace.

## Host a copy

1. Use a dedicated Cloud Storage location for the visualization assets. Copy [the bundle](nullPreserver-bundled.js), [configuration](viz-config.json) and [stylesheet](styles.css) there.
2. Update the `resource` paths in [manifest.json](manifest.json) to match. Update the logo and icon URLs if you host those assets yourself.
3. Upload the manifest next to the assets. Make the visualization files readable by the report’s users and verify the paths against [Google’s manifest reference](https://developers.google.com/data-studio/visualization/manifest-reference). Only upload visualization assets.

## License

[MIT](LICENSE)
