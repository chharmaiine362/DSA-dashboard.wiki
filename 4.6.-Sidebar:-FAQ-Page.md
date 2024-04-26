## FAQ Page Functionality and Code Integration

### Accessing the FAQ Page

**Sidebar Navigation**

The FAQ page is accessible via a dedicated link in the sidebar navigation of the application. This setup ensures that users can quickly find the FAQ section from anywhere within the app.

<img width="251" alt="Screenshot 2024-04-26 at 2 28 49 AM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/dc67d9d9-5313-4505-a3c2-2d549da0feb9">



**Code Implementation**

The sidebar includes a link to the FAQ page, marked with an archive icon for easy recognition. Attached below is the relevant code from the `Sidebar` component:

```jsx
import { Link } from 'react-router-dom';
import { BsFillArchiveFill } from 'react-icons/bs';

function Sidebar() {
    return (
        <aside>
            <ul>
                <li>
                    <Link to="/FAQ">
                        <BsFillArchiveFill className='icon'/> FAQ
                    </Link>
                </li>
            </ul>
        </aside>
    );
}

```
**Link Component:** Uses React Router's Link component to provide a clickable navigation item.

**Icon:** An archive icon (BsFillArchiveFill) visually represents the FAQ section.

### FAQ Page Layout and Interaction

<img width="1680" alt="Screenshot 2024-04-26 at 2 29 24 AM" src="https://github.com/chharmaiine362/DSA-dashboard/assets/158123616/596482b0-1da7-4261-8374-a3f924592918">

### Accordion Components
The FAQ page uses the Material-UI [Accordion components](https://mui.com/material-ui/react-accordion/) to properly organise and display frequently asked questions in a collapsible format. This allows users to expand and collapse questions to view answers as needed.

**Code Implementation**

The FAQ page is built using several Material-UI components to create a series of expandable lists. 
```jsx
import React from 'react';
import Box from "@mui/material/Box";
import Accordion from "@mui/material/Accordion";
import AccordionSummary from "@mui/material/AccordionSummary";
import AccordionDetails from "@mui/material/AccordionDetails";
import Typography from "@mui/material/Typography";
import ExpandMoreIcon from "@mui/icons-material/ExpandMore";

const FAQ = () => {
    const questions = ['Question_1', 'Question_2', 'Question_3', 'Question_4', 'Question_5'];
    const answers = ['Answer_1', 'Answer_2', 'Answer_3', 'Answer_4', 'Answer_5'];

    return (
        <Box sx={{
            /* Styling details omitted for brevity */
        }}>
            {questions.map((question, index) => (
                <Accordion key={index} defaultExpanded>
                    <AccordionSummary expandIcon={<ExpandMoreIcon />}>
                        <Typography>{question}</Typography>
                    </AccordionSummary>
                    <AccordionDetails>
                        <Typography>{answers[index]}</Typography>
                    </AccordionDetails>
                </Accordion>
            ))}
        </Box>
    );
};
```
**Accordion:** Used to create individual collapsible panels for each question.

**AccordionSummary:** Contains the question text and an expand/collapse icon.

**AccordionDetails:** Holds the answer text, visible when the panel is expanded.

### Styling Details
The FAQ section is styled for clarity and ease of use, with distinctive colours to differentiate between the question headers and the answers for enhanced readability.

**Code Implementation**

Styling is applied directly within the Box component using the sx prop, targeting Material-UI's CSS classes and elements. The following code highlights the essential styling aspects:
```jsx
<Box sx={{
    margin: '40px',
    width: '150%', // Adjusted for full container width
    '.MuiPaper-root': {
        backgroundColor: '#658fb9', // Light blue background for accordion
        color: 'white', // White text for visibility
        boxShadow: 'none', // No shadows for a cleaner look
        '&:not(:last-child)': {
            marginBottom: '30px', // Space between items
        },
    },
    '.MuiAccordionDetails-root': {
        backgroundColor: '#405370', // Darker shade for details
        color: 'white', // Text color
    },
    '.MuiAccordionSummary-root': {
        borderBottom: '1px solid white', // Visual separation
    },
    '.MuiButtonBase-root': {
        color: 'white', // Icon color
    }
}}>
```
**Colours and Margins:** Specific colours and margins are used to ensure the accordion elements are visually appealing and distinct.
**Text and Background Colours:** Contrasting colours improve readability and user focus.