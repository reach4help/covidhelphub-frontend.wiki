# Styling Guideline


The styling of the components is performed using React Bootstrap along with Styled Components. The [figma styling sheet](https://www.figma.com/file/PgYaf0sV88x6P9UxoEgXJB/Reach4Help-Organization-Dashboard?node-id=1266%3A162) can be referenced for default styling as well as the names of custom styling variables.

- Please use React Bootstrap components as much as possible utilizing the custom Bootstrap theme variables located inside _src/theme/bootstrap_ folder. 
- Styled Components should only be used if Bootstrap components are not available or if the required component is significantly different from what's available in the bootstrap library (e.g. making the vertical navbar from the bootstrap's horizontal navbar).
- For typography, try to use the HTML elements (h1, h2 .., p) directly as much as possible.
- The app doesn't need to look exactly as the [Figma Design](https://www.figma.com/file/PgYaf0sV88x6P9UxoEgXJB/Reach4Help-Organization-Dashboard?node-id=894%3A856), slight variations is acceptable as long as it matches the overall theme and looks good.

***

## Using React Bootstrap

First import the required components individually rather than the entire library. Importing just the specific components reduces the amount of code being sent to the client.

Import this way:
`import Button from 'react-bootstrap/Button'`

Instead of:
`import { Button } from 'react-bootstrap'`


Custom styling can then be applied using regular bootstrap way and the class names of a particular styling is same as in the [figma styling sheet](https://www.figma.com/file/PgYaf0sV88x6P9UxoEgXJB/Reach4Help-Organization-Dashboard?node-id=1266%3A162). It can also be referenced inside _src/theme/bootstrap/_ folder.

e.g.

This will give a button component styled with gray1 (#333333) color : `<Button variant="outline-gray1"> Click </Button>`

To customize background color of specific components, `className="bg-gray1"`

To change the font size and line height, `className="fs-large lh-large"`

***

## Using Styled Components

Firstly, `import styled from 'styled-components'`

The code for styled components is directly written inside the React component file and the styled component can be used like any other react component while writing the JSX. The custom styles inside styled components can be accessed using the theme props. 

e.g.

This will change the background color of the div element to gray1 (#333333):

```
const StyledDiv = styled.div`
  padding: 1rem;
  margin: 1rem;
  background-color: ${({ theme }) => theme.color.gray1};
`
```
```
return (
  <StyledDiv> children </StyledDiv>
)
```
### General guidelines for styled components
* If you are looking to style a bootstrap component, e.g. a Navbar, use "Styled" as a prefix to name the styled component name - `StyledNavbar`. 
* Use relative units like ems and rems, or percentages and viewport units to size containers, padding, etc.




