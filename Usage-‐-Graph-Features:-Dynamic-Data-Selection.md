## **Dynamic Data Selection**

The Dynamic Data Selection feature of the dashboard allows users to select and view different datasets dynamically. This functionality is crucial for tailoring the data visualization to specific interests or analysis requirements, facilitating both single and comparative dataset views.

### Implementation Details

### 1. Data Type Selection

Dropdown Menu for Data Type: Users can select the type of data they wish to view through a dropdown menu implemented elsewhere in your UI. Upon selection, this interacts with the Home component, specifically updating the selectedDataType prop, which triggers a refresh of the charts to display the selected data.

<img width="275" alt="Screenshot 2024-04-26 at 12 05 43 AM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/f1ceb2c9-b530-4606-9051-e9a6c24ef1a6">

### Code Explanation:

The functionality to update the charts based on data type selection is encapsulated within a React useEffect hook that listens for changes to selectedDataType.

<img width="820" alt="Screenshot 2024-04-25 at 11 44 55 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/a8fcea38-ede9-43a8-bdcb-e4af36571fd8">



### 2. Multiple Data Type Viewing

Handling Multiple Selections: When multiple data types are selected (indicated by selectedDataTypes array), the dashboard can display combined data on the charts. This feature supports comparative analysis across different datasets, enabling users to identify patterns or discrepancies between data types.

### Code Explanation:

The following segment of the useEffect hook handles multiple data type selections:

<img width="852" alt="Screenshot 2024-04-25 at 11 46 28 PM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/73b5e5ce-aa09-496f-bc0d-f67532616979">

The Dynamic Data Selection feature enhances the dashboard's interactivity and user experience by allowing for flexible data visualisation choices. Users can easily switch between different data types or combine them for detailed comparative analyses.

