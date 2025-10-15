# Timelines Chart - Abbreviated Format Support

Fork of [vasturiano/timelines-chart](https://github.com/vasturiano/timelines-chart) with support for abbreviated data format.

## What's Different?

This fork adds support for an **abbreviated data format** that reduces bandwidth and improves performance for large datasets.

### Original Format
```javascript
[{
  "group": "Device 1",
  "data": [{
    "label": "Sensor 1",
    "data": [{
      "timeRange": [1633024800000, 1633028400000],
      "val": 1
    }]
  }]
}]
```

### Abbreviated Format (New!)
```javascript
[{
  "g": "Device 1",
  "d": [{
    "l": "Sensor 1",
    "d": [{
      "t": [1633024800000, 1633028400000],
      "v": 1
    }]
  }]
}]
```

## Key Mappings

| Full Format | Abbreviated | Description |
|-------------|-------------|-------------|
| `group` | `g` | Group name |
| `data` | `d` | Data array |
| `label` | `l` | Label/series name |
| `timeRange` | `t` | Time range array [start, end] |
| `val` | `v` | Value |

## Benefits

- **40-50% smaller payload** for JSON data transfer
- **Faster parsing** in the browser
- **Backward compatible** - still supports the original format
- **Automatic filtering** of empty timeRange arrays

## Installation

### NPM (if publishing)
```bash
npm install timelines-chart-abbreviated
```

### Direct Include
```html
<script src="https://d3js.org/d3.v4.min.js"></script>
<script src="path/to/timelines-chart.js"></script>
```

## Usage

Use exactly like the original library - the format detection is automatic:

```javascript
const myChart = TimelinesChart()
  (document.getElementById('chart'))
    .data(data)  // Can be either format!
    .zQualitative(false)
    .zColorScale(d3.scaleLinear()
      .domain([-1, 0, 1])
      .range(["red", "white", "green"])
    );
```

## Real-World Performance

In our industrial monitoring system with 60+ sensors:
- Original format: ~850KB JSON
- Abbreviated format: ~420KB JSON
- **50% bandwidth reduction**
- Page load improved from 2.5s to 1.2s

## Changes Made

Modified the `parseData()` function in `timelines-chart.js` (around line 9483):

1. Added support for abbreviated property names (`g`, `d`, `l`, `t`, `v`)
2. Added automatic filtering of segments with empty `timeRange` arrays
3. Maintained full backward compatibility with original format

## License

MIT License - same as the original [vasturiano/timelines-chart](https://github.com/vasturiano/timelines-chart)

## Credits

- Original library by [Vasco Asturiano](https://github.com/vasturiano)
- Abbreviated format support added for [GESVIAL VS Industrial Monitoring](https://github.com/mayornaca)

## Contributing

Feel free to open issues or submit PRs. This fork is maintained for production use in industrial monitoring systems.

## Links

- Original Repository: https://github.com/vasturiano/timelines-chart
- Original Documentation: https://github.com/vasturiano/timelines-chart#api-reference
