## **Chart Customisations**

### Colour Schemes: 
The charts feature vibrant colour schemes that are automatically adjusted based on the selected data types. Default colours include shades of pink, blue, yellow, and green to show contrasting differences.

<img width="1674" alt="Screenshot 2024-04-25 at 11 50 45 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/105d164a-e7a8-42fe-8055-4cce0c3b4f14">


### X-axis and Y-axis Customisation: 
Axis labels are styled with white text for clarity against darker backgrounds, enhancing readability.
Legend Customisation: Legends are interactive and positioned at the bottom of the charts. They include colour-filled markers that match the corresponding data series on the charts.

### Legend Customisation: 
Legends on the charts are interactive and strategically positioned at the bottom. They feature colour-filled markers that correspond to the chart series, enhancing the user's ability to match data points with the legend.

The configuration for the legend and its markers is as follows:

```jsx
useState({
    chartOptions: {
        legend: {
            show: true,
            position: 'bottom',
            markers: {
                fillColors: ['#ff75d3'], // Initially set marker fill colors
                width: 12,
                height: 12,
                offsetX: -12,
            },
            labels: {
                colors: '#ffffff' // Set legend text color to white
            },
            ...
        },
        ...
    },
    ...
});

useEffect(() => {
    if (selectedDataType) {
        ...
        setState((prevState) => ({
            ...prevState,
            chartOptions: {
                ...prevState.chartOptions,
                legend: {
                    ...prevState.chartOptions.legend,
                    markers: {
                        fillColors: palette, // Update marker fill colors to match updated color scheme
                        ...
                    },
                    ...
                },
                ...
            },
            ...
        }));
    }
    ...
}, [selectedDataType]);
```


