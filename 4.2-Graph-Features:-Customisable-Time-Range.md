## **Customisable Time Range**

Located at the top of the chart area, the interactive time range slider is a crucial feature on the dashboard that allows users to dynamically adjust the range of data displayed on the charts. This functionality provides a flexible way to view data over different periods, from short-term trends to multi-year analyses.

<img width="1016" alt="Screenshot 2024-04-26 at 4 52 50 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/93031b11-971a-428a-b98f-d2663a24ea32">

Range Selection: The slider supports a range from 1 to 25 (adjustable to your data's context), allowing for short-term to multi-year data analysis through the slice function where we could adjust the data range.

### Implementation Details
The slider is implemented using an HTML <input> element of type range, which is styled and positioned at the top of the chart area for easy access. The slider's values are configurable, currently set to range from 1 to 25, representing the time span in years, months, or any other unit relevant to the displayed data.

### Code Explanation
Here's how the time range slider is integrated into the React component and interacts with the chart data:

```jsx
<label htmlFor="timeRange" className="text-white">Time Range:</label>
   <input
      type="range"
      id="timeRange"
      min="1"
      max="25"
      defaultValue="25"
      onChange={handleRangeChange}
   />
```

HTML Input Element: The input of type range creates the slider.
Range Values: The min and max attributes define the slider's range from 1 to 25. These values can be adjusted based on the dataset's context or requirements.

Default Value: The defaultValue is set to 25, initializing the slider at the maximum range.
Event Handling: The onChange attribute is linked to the handleRangeChange function, which updates the chart data as the slider value changes.

### Function handleRangeChange
This function captures the slider's value, which represents the selected time range, and updates the chart's state accordingly:

```jsx
const handleRangeChange = (event) => {
    const range = parseInt(event.target.value);
    setState((prevState) => ({
        ...prevState,
        chartOptions: {
            ...prevState.chartOptions,
            xaxis: {
                ...prevState.chartOptions.xaxis,
                categories: jsonData.years.slice(0, range), // Adjust x-axis categories based on slider
                labels: {
                    show: true,
                    style: {
                        colors: '#263043'
                    }
                }
            },
        },
        series: prevState.series.map((item) => ({
            ...item,
            data: item.originalData.slice(0, range), // Adjust data range for series
        })),
    }));
};
```

Updating Axis Categories: The xaxis.categories is updated to reflect only the portion of years up to the selected range using the slice function on the jsonData.years array.

Updating Data Series: Each series' data is similarly updated to display only values up to the selected range, ensuring that the charts dynamically reflect changes and present relevant data visualisations.



