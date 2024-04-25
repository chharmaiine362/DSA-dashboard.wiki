GitHub Wiki Page for React Dashboard
Overview
This Wiki page serves as a guide to the functionalities and features of the interactive dashboard built using React and ApexCharts. The dashboard provides visual insights into data through customizable graphs that users can interact with to explore different datasets over various time ranges.

Getting Started
The dashboard is located on the homepage of our application and can be accessed directly through the main navigation bar. It offers multiple interactive chart types, including bar and line charts, to provide a comprehensive view of the data.

Dashboard Features
1. Dynamic Data Selection
Data Type Selection: Users can select the type of data they wish to view through a dropdown menu, which dynamically updates the charts to display the relevant information.
Multiple Data Type Viewing: Users can select multiple data types to view combined data on the charts. This feature is particularly useful for comparative analysis across different datasets.

2. Customisable Time Range
Interactive Time Range Slider: Located at the top of the chart area, the slider allows users to adjust the range of data displayed on the charts. Moving the slider automatically updates the charts to reflect data from the selected time frame.
Range Selection: The slider supports a range from 1 to 25 (adjustable to your data's context), allowing for short-term to multi-year data analysis.

3. Chart Customisations
Colour Schemes: The charts feature vibrant colour schemes that are automatically adjusted based on the selected data types. Default colours include shades of pink, blue, yellow, and green to show contrasting differences.
X-axis and Y-axis Customisation: Axis labels are styled with white text for clarity against darker backgrounds, enhancing readability.
Legend Customisation: Legends are interactive and positioned at the bottom of the charts. They include colour-filled markers that match the corresponding data series on the charts.

4. Responsive Layout
Flexible Chart Container: Charts are housed within a responsive container that adjusts to different screen sizes, ensuring an optimal viewing experience on both desktop and mobile devices.
Column Layout: The dashboard uses a column layout to organise charts neatly, allowing for side-by-side comparisons of different chart types.

Example Usage:
// Render a line chart with data for 'DataType1'
<Chart
  options={state.chartOptions}
  series={state.series}
  type="line"
  width="450"
/>

