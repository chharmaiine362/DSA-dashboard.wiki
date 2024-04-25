## **Responsive Layout**

Overview: The dashboard is designed with a responsive layout to ensure it adapts to various device screens, providing an optimal viewing experience for all users. This section explains how the flexible chart container and column layout are implemented to enhance usability and accessibility.

Implementation Details
1. Flexible Chart Container
Adapting to Screen Sizes
Charts are contained within a flexible container that adjusts dynamically to different screen sizes. This responsiveness ensures that the charts are always visible and legible, regardless of the device used to access the dashboard.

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

