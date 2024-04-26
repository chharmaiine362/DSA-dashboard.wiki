## **Responsive Layout**

The dashboard is designed with a responsive layout to ensure it adapts to various device screens, providing an optimal viewing experience for all users. This section explains how the flexible chart container and column layout are implemented to enhance usability and accessibility.

### Implementation Details
### 1. Flexible Chart Container
Adapting to Screen Sizes
Charts are contained within a flexible container that adjusts dynamically to different screen sizes. This responsiveness ensures that the charts are always visible and legible, regardless of the device used to access the dashboard.

Here's how the responsive chart container is defined in the React component:

```jsx
<div className="chart-container" style={{ display: 'flex', flexDirection: 'column' }}>
    ...
</div>

```

**Flexbox Container:** The div with the class chart-container utilises CSS Flexbox (display: 'flex') with a flexDirection of 'column', which helps in stacking child elements vertically. This setup is inherently responsive, adjusting to the width of the parent container.


### 2. Column Layout: 
We adopted a column layout that accurately arranges charts to enable users to draw comparisons between different types of charts side by side. This layout is useful for comparative analysis, enabling users to easily visualise differences and similarities between datasets.

The column layout is implemented using additional responsive styling within the component:
```jsx
<div className="row" style={{ display: 'flex', gap: '20px' }}>
    <div className="col-5">
        <Chart
            options={state.chartOptions}
            series={state.series}
            type="bar"
            width="450"
        />
    </div>
    <div className="col-5">
        <Chart
            options={{
                ...state.chartOptions,
                legend: {
                    ...state.chartOptions.legend,
                    markers: {
                        ...state.chartOptions.legend.markers,
                        strokeWidth: 10 // Increase marker stroke width to make circles visible
                    }
                }
            }}
            series={state.series}
            type="line"
            width="450"
        />
    </div>
</div>
```
**Flexbox for Rows:** The row div also utilises Flexbox (display: 'flex'), aligning child div elements (columns) side-by-side with a gap of '20px' between them. Each column (col-5) is set to hold charts, ensuring that the charts are equally spaced and aligned, facilitating easy comparison.

**Width Customisation**: Each chart within the columns is given a specific width (width: '450'), which helps maintain consistency in chart size across different screen resolutions.
