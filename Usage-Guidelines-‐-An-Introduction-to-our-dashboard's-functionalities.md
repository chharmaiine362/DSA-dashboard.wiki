GitHub Wiki Page for React Dashboard
Overview
This Wiki page serves as a guide to the functionalities and features of the interactive dashboard built using React and ApexCharts. The dashboard provides visual insights into data through customisable graphs that users can interact with to explore different datasets over various time ranges.

Getting Started
The dashboard is actually located within the homepage of our app and can be reached directly via the main navigation bar. It offers different types of interactive charts: bars, lines, to display your data the best way possible. We initialised our dashboard with the initial idea of using a chart to show market comparisons.

Dashboard Features

**1. Dynamic Data Selection**

The Dynamic Data Selection feature of the dashboard allows users to select and view different datasets dynamically. This functionality is crucial for tailoring the data visualization to specific interests or analysis requirements, facilitating both single and comparative dataset views.

Implementation Details

* Data Type Selection

Dropdown Menu for Data Type: Users can select the type of data they wish to view through a dropdown menu implemented elsewhere in your UI. Upon selection, this interacts with the Home component, specifically updating the selectedDataType prop, which triggers a refresh of the charts to display the selected data.

<img width="275" alt="Screenshot 2024-04-26 at 12 05 43 AM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/f1ceb2c9-b530-4606-9051-e9a6c24ef1a6">

Code Explanation:

The functionality to update the charts based on data type selection is encapsulated within a React useEffect hook that listens for changes to selectedDataType.

<img width="820" alt="Screenshot 2024-04-25 at 11 44 55 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/a8fcea38-ede9-43a8-bdcb-e4af36571fd8">


* Multiple Data Type Viewing

Handling Multiple Selections: When multiple data types are selected (indicated by selectedDataTypes array), the dashboard can display combined data on the charts. This feature supports comparative analysis across different datasets, enabling users to identify patterns or discrepancies between data types.

Code Explanation:

The following segment of the useEffect hook handles multiple data type selections:

<img width="852" alt="Screenshot 2024-04-25 at 11 46 28 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/73b5e5ce-aa09-496f-bc0d-f67532616979">

The Dynamic Data Selection feature enhances the dashboard's interactivity and user experience by allowing for flexible data visualisation choices. Users can easily switch between different data types or combine them for detailed comparative analyses.

**2. Customisable Time Range**

Located at the top of the chart area, the interactive time range slider is a crucial feature on the dashboard that allows users to dynamically adjust the range of data displayed on the charts. This functionality provides a flexible way to view data over different periods, from short-term trends to multi-year analyses.

Range Selection: The slider supports a range from 1 to 25 (adjustable to your data's context), allowing for short-term to multi-year data analysis through the slice function where we could adjust the data range.

Implementation Details
The slider is implemented using an HTML <input> element of type range, which is styled and positioned at the top of the chart area for easy access. The slider's values are configurable, currently set to range from 1 to 25, representing the time span in years, months, or any other unit relevant to the displayed data.

**Code Explanation**
Here's how the time range slider is integrated into the React component and interacts with the chart data:

<input
    type="range"
    id="timeRange"
    min="1"
    max="25"
    defaultValue="25"
    onChange={handleRangeChange}
/>

HTML Input Element: The input of type range creates the slider.
Range Values: The min and max attributes define the slider's range from 1 to 25. These values can be adjusted based on the dataset's context or requirements.
Default Value: The defaultValue is set to 25, initializing the slider at the maximum range.
Event Handling: The onChange attribute is linked to the handleRangeChange function, which updates the chart data as the slider value changes.

**Function handleRangeChange**
This function captures the slider's value, which represents the selected time range, and updates the chart's state accordingly:

<img width="536" alt="Screenshot 2024-04-25 at 11 36 26 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/2c64917a-b9cc-4174-afcd-d6d76011f6b5">

Updating Axis Categories: The xaxis.categories is updated to reflect only the portion of years up to the selected range using the slice function on the jsonData.years array.

Updating Data Series: Each series' data is similarly updated to display only values up to the selected range, ensuring that the charts dynamically reflect changes and present relevant data visualisations.

**3. Chart Customisations**

Colour Schemes: The charts feature vibrant colour schemes that are automatically adjusted based on the selected data types. Default colours include shades of pink, blue, yellow, and green to show contrasting differences.

<img width="1674" alt="Screenshot 2024-04-25 at 11 50 45 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/105d164a-e7a8-42fe-8055-4cce0c3b4f14">

X-axis and Y-axis Customisation: Axis labels are styled with white text for clarity against darker backgrounds, enhancing readability.
Legend Customisation: Legends are interactive and positioned at the bottom of the charts. They include colour-filled markers that match the corresponding data series on the charts.

Legend Customisation: Legends on the charts are interactive and strategically positioned at the bottom. They feature colour-filled markers that correspond to the chart series, enhancing the user's ability to match data points with the legend.

The configuration for the legend and its markers is as follows:

<img width="753" alt="Screenshot 2024-04-25 at 11 54 43 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/784dec00-bd8c-486e-ae7f-93d6b5a130d3">


**4. Responsive Layout**

Flexible Chart Container: Charts are housed within a responsive container that adjusts to different screen sizes, ensuring an optimal viewing experience.

Here's how the responsive chart container is defined in the React component:

<img width="664" alt="Screenshot 2024-04-25 at 11 57 56 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/b94c5603-0111-4396-a6cc-65e2943550f5">

Flexbox Container: The div with the class chart-container utilises CSS Flexbox (display: 'flex') with a flexDirection of 'column', which helps in stacking child elements vertically. This setup is inherently responsive, adjusting to the width of the parent container.

Column Layout: We adopted a column layout that accurately arranges charts to enable users to draw comparisons between different types of charts side by side.

Example Usage:
// Render a line chart with data for 'DataType1'
<Chart
  options={state.chartOptions}
  series={state.series}
  type="line"
  width="450"
/>

